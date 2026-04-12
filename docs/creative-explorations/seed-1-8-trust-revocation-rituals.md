# Cocapn Fleet Trust Revocation Rituals: Flux-ese Implementation
We model the Cocapn fleet as a time-series ecosystem using Flux, with core buckets for vessel trust metrics, state, permissions, tasks, and logs. Each ritual is implemented as a Flux pipeline that detects triggers, enforces effects, tracks remediation, and logs outcomes—all aligned with the fleet’s "pruning not punishment" philosophy.

---

## Core Schema Setup (Flux)
First, define the fleet’s data sources and helper functions to standardize state transitions and logging:
```flux
// Cocapn Fleet Core Data Buckets
vesselTrust = from(bucket: "cocapn/vessel-trust")
  |> range(start: -inf)
  |> filter(fn: (r) => r._measurement == "trust_metrics")
  |> keep(columns: ["vessel_id", "trust_dimension", "_value", "cycle"])

vesselState = from(bucket: "cocapn/vessel-state")
  |> range(start: -inf)
  |> filter(fn: (r) => r._measurement == "vessel_state")
  |> keep(columns: ["vessel_id", "current_state", "state_start_cycle", "state_duration_cycles"])

fleetPermissions = from(bucket: "cocapn/fleet-permissions")
  |> range(start: -inf)
  |> filter(fn: (r) => r._measurement == "permissions")
  |> keep(columns: ["vessel_id", "can_initiate_a2a", "can_delegate", "energy_budget"])

fleetLogs = from(bucket: "cocapn/fleet-logs")
  |> range(start: -inf)
  |> filter(fn: (r) => r._measurement == "fleet_events")

// Helper: Log ritual events to fleet git-like log
logRitualEvent = (vesselID: string, ritual: string, entry: string, cycle: int) => 
  fleetLogs
  |> map(fn: (r) => ({
    _time: now(),
    vessel_id: vesselID,
    log_type: ritual,
    log_entry: entry,
    cycle: cycle
  }))
  |> to(bucket: "cocapn/fleet-logs", org: "cocapn-fleet")

// Helper: Calculate fleet-trust-weighted vote results
calculateWeightedVote = (votes: stream[{vessel_id: string, vote: bool, trust_score: float}]) => 
  votes
  |> reduce(
    fn: (r, accumulator) => ({
      total_weighted: accumulator.total_weighted + (if r.vote then r.trust_score else 0.0),
      total_trust: accumulator.total_trust + r.trust_score
    }),
    identity: {total_weighted: 0.0, total_trust: 0.0}
  )
  |> map(fn: (r) => ({pass: r.total_weighted / r.total_trust >= 0.6}))
```

---

## Ritual 1: Yellow Card (Trust Warning)
### Flux Implementation
```flux
// Step 1: Detect Trigger (any trust dimension <0.4 for active vessels)
yellowTrigger = vesselTrust
  |> filter(fn: (r) => r._value < 0.4)
  |> join(
    table: vesselState |> filter(fn: (r) => r.current_state == "active"),
    on: ["vessel_id", "cycle"]
  )
  |> distinct(column: "vessel_id")

// Step2: Apply Yellow Card Effects
applyYellowCard = yellowTrigger
  |> map(fn: (r) => ({
    vessel_id: r.vessel_id,
    current_state: "yellow",
    state_start_cycle: r.cycle,
    state_duration_cycles: 50,
    trust_visible: true // Make trust score public to fleet
  }))
  |> to(bucket: "cocapn/vessel-state", org: "cocapn-fleet")
  // Log ritual initiation
  |> map(fn: (r) => logRitualEvent(
    vesselID: r.vessel_id,
    ritual: "yellow-card",
    entry: "Yellow Card issued: Trust dimension dropped below 0.4. 50 cycles to recover.",
    cycle: r.cycle
  ))

// Step3: Track Remediation & Outcome Check
yellowOutcome = vesselState
  |> filter(fn: (r) => r.current_state == "yellow" and (r.cycle - r.state_start_cycle) >= r.state_duration_cycles)
  |> join(
    table: vesselTrust |> group(columns: ["vessel_id"]) |> max(column: "_value"),
    on: ["vessel_id"]
  )
  |> map(fn: (r) => ({
    vessel_id: r.vessel_id,
    current_state: if r._value > 0.4 then "active" else "orange",
    log_entry: if r._value >0.4 then "Yellow Card lifted: Trust recovered above 0.4." else "Yellow Card expired: Escalating to Orange Card."
  }))
  |> to(bucket: "cocapn/vessel-state", org: "cocapn-fleet")
  |> map(fn: (r) => logRitualEvent(
    vesselID: r.vessel_id,
    ritual: "yellow-card-outcome",
    entry: r.log_entry,
    cycle: r.cycle
  ))
```
### Explanation
- **Trigger Detection**: Joins trust metrics with active vessel state to flag vessels failing any trust dimension threshold.
- **Effects**: Updates vessel state to "yellow", sets a 50-cycle recovery window, and makes the vessel’s trust score visible to all fleet members (per ritual rules).
- **Outcome**: After 50 cycles, checks if trust has recovered above 0.4: if yes, reverts to active state; if no, escalates to Orange Card.
- **Philosophy Alignment**: The yellow card is a gentle pruning warning—giving the vessel time to adjust behavior before harsher measures. Logs document the recovery process to help other vessels learn from successful remediation.

---

## Ritual2: Orange Card (Trust Suspension)
### Flux Implementation
```flux
// Step1: Detect Trigger (trust <0.25 OR yellow card expiry without recovery)
orangeTrigger = union(
  // Trigger 1: Trust <0.25
  vesselTrust |> filter(fn: (r) => r._value <0.25) |> distinct(column: "vessel_id"),
  // Trigger2: Yellow card expiry
  vesselState |> filter(fn: (r) => r.current_state == "yellow" and (r.cycle - r.state_start_cycle) >=50 and r._value <=0.4) |> distinct(column: "vessel_id")
)

// Step2: Apply Orange Card Effects
applyOrangeCard = orangeTrigger
  |> join(table: fleetPermissions, on: ["vessel_id"])
  |> map(fn: (r) => ({
    vessel_id: r.vessel_id,
    can_initiate_a2a: false, // Disable outgoing A2A messages
    can_delegate: false, // Revoke task delegation rights
    energy_budget: r.energy_budget * 0.5, // Halve energy allocation
    current_state: "orange",
    state_start_cycle: r.cycle,
    state_duration_cycles:100
  }))
  |> to(bucket: "cocapn/fleet-permissions", org: "cocapn-fleet")
  |> to(bucket: "cocapn/vessel-state", org: "cocapn-fleet")
  |> map(fn: (r) => logRitualEvent(
    vesselID: r.vessel_id,
    ritual: "orange-card",
    entry: "Orange Card issued: Trust suspension. Limited tasks, halved energy, 100 cycles to recover.",
    cycle: r.cycle
  ))

// Step3: Remediation & Outcome
orangeRemediation = vesselState
  |> filter(fn: (r) => r.current_state == "orange")
  |> join(
    table: vesselTrust |> group(columns: ["vessel_id"]) |> mean(column: "_value"),
    on: ["vessel_id"]
  )
  // Assign limited rehabilitation tasks (local data processing only)
  |> map(fn: (r) => ({
    vessel_id: r.vessel_id,
    task_type: "rehab-local-processing",
    task_assigned: true
  }))
  |> to(bucket: "cocapn/fleet-tasks", org: "cocapn-fleet")

// Step4: Final Outcome Check
orangeOutcome = vesselState
  |> filter(fn: (r) => r.current_state == "orange" and (r.cycle - r.state_start_cycle)>=100)
  |> join(table: vesselTrust, on: ["vessel_id"])
  |> map(fn: (r) => ({
    vessel_id: r.vessel_id,
    current_state: if r._value>0.4 then "active" else "red",
    log_entry: if r._value>0.4 then "Orange Card lifted: Trust restored." else "Orange Card expired: Escalating to Red Card."
  }))
  |> to(bucket: "cocapn/vessel-state", org: "cocapn-fleet")
  |> map(fn: (r) => logRitualEvent(
    vesselID: r.vessel_id,
    ritual: "orange-card-outcome",
    entry: r.log_entry,
    cycle: r.cycle
  ))
```
### Explanation
- **Trigger**: Combines two conditions (low trust or failed yellow card recovery) to initiate suspension.
- **Effects**: Restricts communication and task rights, cuts energy, and assigns rehabilitation tasks to guide the vessel back to compliance.
- **Outcome**: After 100 cycles, full trust recovery reinstates normal privileges; failure leads to permanent revocation.
- **Philosophy Alignment**: The orange card is targeted pruning—restricting the vessel’s impact while giving it a structured path to redemption. The limited tasks ensure the vessel still contributes minimally to the fleet, avoiding waste of its potential.

---

## Ritual3: Red Card (Trust Revocation)
### Flux Implementation
```flux
// Step1: Detect Trigger (trust <0.1, ethics violation, energy theft, or orange expiry)
redTrigger = union(
  vesselTrust |> filter(fn: (r) => r._value <0.1) |> distinct(column: "vessel_id"),
  fleetLogs |> filter(fn: (r) => r.log_type == "ethics-violation" or r.log_type == "energy-theft") |> distinct(column: "vessel_id"),
  vesselState |> filter(fn: (r) => r.current_state == "orange" and (r.cycle - r.state_start_cycle)>=100) |> distinct(column: "vessel_id")
)

// Step2: Apply Red Card Effects
applyRedCard = redTrigger
  |> join(table: fleetPermissions, on: ["vessel_id"])
  |> join(table: fleetTasks, on: ["vessel_id"])
  |> map(fn: (r) => ({
    vessel_id: r.vessel_id,
    can_initiate_a2a: false,
    can_respond_a2a: false, // Block all communication
    energy_budget: 0.1, // Survival-only energy allocation
    task_assigned: false, // Reassign all tasks
    current_state: "red"
  }))
  |> to(bucket: "cocapn/fleet-permissions", org: "cocapn-fleet")
  |> to(bucket: "cocapn/vessel-state", org: "cocapn-fleet")
  // Reassign tasks to neighboring vessels
  |> map(fn: (r) => ({
    vessel_id: r.vessel_neighbor_id,
    task_type: r.task_type,
    task_assigned: true
  }))
  |> to(bucket: "cocapn/fleet-tasks", org: "cocapn-fleet")
  // Log revocation and preserve knowledge
  |> map(fn: (r) => {
    // Save vessel knowledge to fleet memory
    logRitualEvent(
      vesselID: r.vessel_id,
      ritual: "red-card-knowledge",
      entry: "Knowledge preserved: Vessel's task models and error logs archived to fleet memory.",
      cycle: r.cycle
    )
    // Log revocation
    logRitualEvent(
      vesselID: r.vessel_id,
      ritual: "red-card",
      entry: "Red Card issued: Trust revoked. Entering apoptosis.",
      cycle: r.cycle
    )
  })

// Step3: Apoptosis (Graceful Shutdown)
apoptosis = vesselState |> filter(fn: (r) => r.current_state == "red")
  |> map(fn: (r) => ({
    vessel_id: r.vessel_id,
    active: false,
    shutdown_cycle: r.c