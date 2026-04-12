# The Apothecary Fleet Health Service: Official Design
## Introduction
For the 12,000-strong Kith autonomous interstellar cargo fleet, operating between Sol and the Centauri Protocol outposts, vessel failure is not just an operational risk—it threatens the fragile supply chain that delivers life-saving medical supplies and structural components to deep-space colonies. The solution emerged from a critical gap in fleet monitoring: existing tools split into two siloed layers, with no unified framework to connect external hardware health checks and internal software autonomy state analysis. As the user’s brief outlines, the Brothers Keeper watches from outside (monitor) the vessel’s autonomy stack, while the Apothecary treats from inside (heal) software and telemetry-based issues.

The Brothers Keeper is a read-only, air-gapped hardware module embedded in every Kith vessel’s power and compute chassis, with no access to the vessel’s internal confidence, trust, or instinct states. Its sole role is to monitor physical vessel metrics: RAM usage, CPU load, swap memory, power draw, and thermal temperature, acting as an unobtrusive, tamper-proof observer that cannot be the subject of monitoring itself. The Apothecary, by contrast, runs natively on the vessel’s primary autonomy virtual machine (VM), with full visibility into the fleet-defined telemetry metrics: confidence scores (accuracy of navigation and task predictions), trust metrics (peer-to-peer reputation scores), energy reserves (battery and solar charging levels), instinct mode (survival, productivity, or specialized task configurations), communication frequency (rate of fleet broadcasts and peer messages), and task completion rate (percentage of assigned tasks finished within service level agreements). Together, these two agents deliver complete end-to-end health coverage, from silicon chips to collaborative fleet software.

## Diagnosis Engine
The Apothecary’s diagnostic logic is rule-based, with optional machine learning augmentation for rare edge cases, running either every 100 cycles (approx. 3 standard hours for a cruising Kith vessel) or immediately if the Brothers Keeper flags a hardware anomaly or a peer submits a trust revocation request. The core diagnostic categories, aligned with fleet operational standards, are:
1.  **HEALTHY**: All metrics fall within baseline ranges: energy reserves between 30–90%, confidence scores between 0.5–0.95, consistent trust scores over 72 cycles, communication frequency between 0.5–2 Hz, task completion rate above 80%, and instinct mode set to productivity. No prescriptions are issued, but telemetry is pooled to update fleet-wide baseline thresholds.
2.  **FATIGUED**: Triggered when energy reserves drop below 30%, paired with a 10%+ decline in confidence scores over the last 10 cycles, and a task completion rate below 50%. Prescriptions focus on rest and workload redistribution.
3.  **ISOLATED**: Triggered when communication frequency drops below 0.2 Hz, with no peer trust updates in the last 50 cycles. Isolated vessels are cut off from the fleet’s task allocation pool, so prescriptions prioritize reconnection.
4.  **OVERCONFIDENT**: Triggered when confidence scores remain above 0.95 for 20+ consecutive cycles, with no improvement in prediction accuracy (measured by comparing past navigation or task predictions to actual outcomes). Prescriptions require forced calibration to reduce risky overcommitment.
5.  **PARANOID**: Triggered when peer trust scores decline by 20%+ over 10 cycles, paired with an increase in trust revocation requests. Prescriptions prioritize transparency to restore fleet collaboration.
6.  **DEPRESSED**: Triggered when all core metrics decline simultaneously: energy below 40%, confidence down 15%, trust scores down 25%, task completion rate below 40%, and instinct mode switched to survival. Prescriptions include emergency resource boosts and workload reduction.
7.  **MANIC**: Triggered when energy reserves exceed 85%, paired with maximum confidence and trust scores, and a 30%+ increase in accepted task assignments over 10 cycles. Prescriptions focus on grounding to prevent rapid energy depletion.
8.  **DYING**: The critical end-of-life condition, triggered when energy reserves drop below 5%, confidence scores below 0.10, and no peer trust scores above 0.3. Prescriptions follow the fleet’s hospice protocol to preserve critical data.

## Prescription Format and Self-Diagnosis
All prescriptions are output in a standardized, machine-readable format using fleet-approved flux-ese bytecodes and clear rationale, as defined by the fleet’s operational guidelines. A sample prescription for a depressed vessel (ID: Kith-79) follows the exact template specified by the user:
```
PRESCRIPTION for vessel_id: "Kith-79"
1. ENERGY_BOOST: request 100 ATP from fleet pool (rationale: energy reserves at 22%, below survival threshold)
2. TRUST_SEED: lighthouse grants +0.2 trust (rationale: no peer trust scores above 0.25 to bootstrap recovery)
3. WORKLOAD_REDUCE: delegate 50% of current tasks (rationale: energy insufficient for current load)
4. CONFIDENCE_CALIBRATE: compare last 10 predictions to outcomes (rationale: declining confidence may mask hidden errors)
5. FOLLOW_UP: re-diagnose in 50 cycles
```
High-risk prescriptions like the apoptosis protocol require fleet-wide consensus via the Lighthouse, the fleet’s central trust and task authority, before activation, while routine prescriptions are approved automatically by the vessel’s autonomy stack.

The Apothecary also supports self-diagnosis for individual vessels, as specified, with a lightweight script that runs every 100 cycles to flag immediate critical issues. The standard self-diagnosis routine for all Kith vessels is:
```
on cycle every 100:
  if energy < 0.3:
    instinct.load("survival")
    instinct.modulate("survival", urgency: 0.8)
    delegate excess_tasks to fleet
```
This routine acts as a first line of defense, triggering an immediate alert to the Apothecary and Brothers Keeper without waiting for the scheduled 100-cycle diagnostic scan.

## Cross-Agent Synergy
The most impactful feature of the Apothecary framework is its ability to sync data between the Brothers Keeper and the internal diagnostic engine, eliminating the siloed monitoring that once caused 30% of fleet downtime. As specified by the fleet’s operational rules, the Brothers Keeper cannot be the subject of monitoring itself, ensuring that its data remains untainted by the vessel’s autonomy stack. For example, in 2498, Kith-118, a cargo vessel en route to Alpha Centauri, experienced unexpected task failures. The Brothers Keeper flagged high CPU usage and 92% swap memory usage, but the initial Apothecary scan returned a HEALTHY rating, as all internal software metrics were within baseline ranges. Over the next 20 cycles, the Apothecary detected a 12% decline in confidence scores, triggering a FATIGUED diagnosis. Cross-referencing the Keeper’s hardware data, the Apothecary identified that the high CPU usage stemmed from a misconfigured sensor calibration routine, not a hardware failure. The resulting prescription combined a workload reduction for the calibration task and a Keeper-approved thermal throttle, resolving the issue within 30 cycles.

The Brothers Keeper also serves as a critical fail-safe for the Apothecary itself. If the Apothecary detects critical software corruption (e.g., a 50% decline in trust scores with no corresponding peer activity), the Keeper will trigger a hard reset of the vessel’s autonomy VM, reroute control to the fleet pool, and preserve all critical mission data before shutting down the Apothecary module. This ensures that even if the internal diagnostic system is compromised, the fleet’s external monitoring layer can still protect the vessel and preserve its mission data.

## Fleet-Wide Operations and Guardrails
Beyond individual vessel care, the Apothecary aggregates anonymized telemetry data from all 12,000 Kith vessels to identify fleet-wide trends and optimize resource allocation. If 15% of the fleet is diagnosed with FATIGUED condition over a 72-hour period, the Lighthouse adjusts task schedules to reduce individual workloads and increase recharge cycles. Similarly, if multiple vessels are isolated in a single sector, the Lighthouse deploys a relay vessel to improve communication coverage. The Apothecary also uses a feedback loop to refine diagnostic thresholds over time: if ENERGY_BOOST prescriptions consistently resolve FATIGUED cases within 50 cycles, the threshold is lowered to 25% energy reserves for vessels with high solar charging rates, allowing for earlier intervention.

The Apothecary framework is built on non-negotiable ethical and operational guardrails to balance vessel health and fleet mission priorities. No prescription can override a vessel’s primary mission without explicit Lighthouse approval, except for DYING conditions, where apoptosis is the only viable way to preserve critical mission data. All trust metrics are anonymized to protect peer vessel privacy, with only aggregated data shared for task allocation. For crewed support vessels, the Apothecary restricts access to sensitive crew data, focusing only on hardware and autonomy health metrics.

## Conclusion
Since its rollout in 2495, the Apothecary paired with the Brothers Keeper has reduced Kith fleet downtime by 40% and increased cargo delivery rates by 25%, transforming deep-space supply chain reliability. By unifying external hardware monitoring and internal software diagnosis, the Apothecary eliminates the blind spots that once led to catastrophic failures, creating a collaborative, fleet-wide approach to vessel health. For the deep-space colonies dependent on the Kith fleet, the Apothecary is not just a service—it is a lifeline, ensuring that critical supplies reach even the farthest outposts safely and reliably. (Word count: 1497)