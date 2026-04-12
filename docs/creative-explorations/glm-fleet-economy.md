# Fleet Energy Economics: ATP Markets, Priority Queuing, and Circadian Rhythms for AI Agent Fleets

**Design Paper v1.0 — April 2026**

---

## Abstract

Autonomous AI agent fleets require robust internal economies to prevent resource tragedies, coordinate compute allocation, and maintain systemic resilience. This paper presents a complete design for energy economics within a fleet of AI vessels, each running a FLUX virtual machine with a unified instruction set spanning energy, trust, confidence, instinct, and time domains. We formalize five interconnected mechanisms—peer-to-peer ATP markets, priority compute queuing, circadian energy modulation, voluntary apoptosis, and fleet-wide emergency reserves—and ground each in concrete mathematics referencing specific FLUX opcodes. The goal: a fleet that self-regulates like a living organism—producing, trading, resting, and dying with purpose.

---

## 1. System Model

A fleet $\mathcal{F} = \{v_1, v_2, \ldots, v_N\}$ consists of $N$ vessels. Each vessel $v_i$ maintains:

- **ATP balance** $E_i(t)$ — energy available at fleet cycle $t$
- **Trust score** $\tau_i(t)$ — accumulated reputation via `TRUST_INIT` (0xC0), `TRUST_UPDATE` (0xC1), decaying via `TRUST_DECAY` (0xC2), with floor enforced by `TRUST_FLOOR` (0xCF)
- **Confidence** $c_i(t)$ — task-specific certainty, fused via `CONF_FUSE` (0x74), read via `CONF_GET` (0x77), decaying via `CONF_DECAY` (0x79)
- **Instinct weight vector** $\mathbf{w}_i$ — modulated by `INST_DECAY` (0xB2), `INST_CONVERGE` (0xB6), extinguished via `INST_EXTINCT` (0xB7), with total mass queried via `INST_SUM` (0xBE)
- **Cycle clock** — read via `CYCLE_READ` (0xEA), with timers via `ALARM_SET` (0xEB)

### Energy Primacy

Energy is the foundational resource. A vessel with $E_i(t) \leq 0$ cannot execute non-trivial opcodes. Energy is generated via `ATP_GEN` (0x98) — converting idle compute cycles or external input into storable ATP — and consumed via `ATP_USE` (0x99). The choice of biological metaphor is deliberate: energy is not abstract compute budget but a tradeable, storable, depletable resource that flows between agents.

---

## 2. ATP Energy Market

### 2.1 Market Design

Each vessel $v_i$ posts *asks* (sell ATP) and *bids* (buy ATP) to a decentralized order book. The market clears every $\Delta t$ cycles using a continuous double auction.

**Ask function.** Vessel $v_i$ willing to sell quantity $q$ at minimum price $p$:
$$A_i(q, p, t) = \begin{cases} 1 & \text{if } E_i(t) > E_i^{\text{reserve}} + q \text{ and } p \geq p_i^{\min}(t) \\ 0 & \text{otherwise} \end{cases}$$

where $E_i^{\text{reserve}}$ is the vessel's self-preservation floor and $p_i^{\min}(t)$ is its reservation price.

**Bid function.** Vessel $v_j$ wanting to buy:
$$B_j(q, p, t) = \begin{cases} 1 & \text{if } \tau_j(t) \cdot p \leq \Phi_j(t) \text{ and } p \leq p_j^{\max}(t) \\ 0 & \text{otherwise} \end{cases}$$

where $\Phi_j(t)$ is the buyer's trust-adjusted budget and $p_j^{\max}(t)$ is its willingness-to-pay ceiling.

### 2.2 Pricing: The Trust-Weighted Clearing Model

The market clearing price $p^*$ at cycle $t$ emerges from trust-weighted matching:

$$p^*(t) = \frac{\sum_i \tau_i(t) \cdot p_i^{\text{ask}} + \sum_j \tau_j(t) \cdot p_j^{\text{bid}}}{\sum_i \tau_i(t) + \sum_j \tau_j(t)}$$

This is not a simple midpoint. High-trust vessels have disproportionate influence on price discovery. A vessel with $\tau = 0.9$ moves the clearing price more than one with $\tau = 0.3$. Trust is not static: `TRUST_DECAY` (0xC2) reduces it each cycle at rate $\lambda_\tau$:

$$\tau_i(t+1) = \max\bigl(\tau_i^{\text{floor}},\; \tau_i(t) \cdot (1 - \lambda_\tau)\bigr)$$

The floor is enforced by `TRUST_FLOOR` (0xCF), preventing a once-trusted vessel from being permanently priced out.

### 2.3 Transfer Mechanics

When a trade executes between $v_i$ (seller) and $v_j$ (buyer) for quantity $q$ at price $p^*$:

$$E_i(t+1) = E_i(t) - q$$
$$E_j(t+1) = E_j(t) + q$$

Trust is cross-updated via `TRUST_TRANSFER` (0xCC):
$$\tau_j(t+1) \mathrel{+}= \alpha_{\text{pay}} \cdot \frac{p^* \cdot q}{\Phi_j(t)}$$
$$\tau_i(t+1) \mathrel{+}= \alpha_{\text{deliver}} \cdot \frac{q}{E_i^{\text{gen}}(t)}$$

Completing payments boosts the buyer's trust; delivering energy boosts the seller's. Default is punished asymmetrically—more than fulfillment is rewarded—to penalize counterparty risk.

### 2.4 Energy Generation via `ATP_GEN` (0x98)

Each vessel generates energy from idle cycles:

$$E_i^{\text{gen}}(t) = \eta_i \cdot C_i^{\text{idle}}(t) \cdot \rho(t)$$

where $C_i^{\text{idle}}$ is unused compute capacity, $\eta_i$ is vessel efficiency, and $\rho(t)$ is the circadian modulation factor (Section 4). A vessel that is busy cannot generate surplus energy to sell—it must either curtail work or buy from the market.

---

## 3. Priority Queuing: Energy as Compute Priority

### 3.1 Queue Priority Function

Compute requests are placed in a shared fleet queue. Each request from $v_i$ carries a priority weight:

$$\pi_i(t) = w_E \cdot \sigma(E_i(t), E^{\text{ref}}) + w_\tau \cdot \tau_i(t) + w_c \cdot \bar{c}_i(t)$$

where:
- $\sigma(E_i, E^{\text{ref}}) = \frac{E_i}{E_i + E^{\text{ref}}}$ is a sigmoid energy saturation function (normalized to $[0,1)$)
- $E^{\text{ref}}$ is a fleet-wide reference energy level
- $\bar{c}_i(t)$ is the vessel's average confidence across active tasks (via `CONF_GET` 0x77)
- $w_E, w_\tau, w_c$ are tunable weights with $w_E + w_\tau + w_c = 1$

### 3.2 Scheduling Algorithm

The fleet scheduler allocates the next compute slot to the request with highest $\pi_i$, breaking ties via `RAND_WEIGHTED` (0xE9) seeded by vessel energy levels. The allocated vessel pays:

$$\Delta E_i = E_{\text{slot}} \cdot \frac{\pi_i}{\pi_{\max}}$$

where $E_{\text{slot}}$ is the base energy cost of a compute slot and $\pi_{\max} = \max_j \pi_j(t)$. Higher-priority vessels pay *less* relative to their energy reserves—this is the subsidy effect. Conversely, low-energy, low-trust vessels face punitive costs:

$$\Delta E_{\text{low}} \approx E_{\text{slot}} \cdot \frac{\pi_{\text{low}}}{\pi_{\max}} \gg E_{\text{slot}} \cdot \epsilon$$

This creates a natural selection pressure: vessels must maintain energy *and* trust to access compute affordably.

### 3.3 Confidence Gating

Before a vessel can enter the priority queue, it must pass a confidence threshold:

$$c_i^{\text{task}} \geq c_{\text{threshold}}(t)$$

If confidence is too low, `CONF_DECAY` (0x79) has degraded the vessel's certainty below the threshold. The vessel must either fuse new evidence via `CONF_FUSE` (0x74) or wait for confidence to rebuild. This prevents deluded or uncertain agents from consuming scarce compute.

---

## 4. Circadian Rhythms: Fleet-Wide Energy Modulation

### 4.1 The Rhythm Function

Biological circadian rhythms modulate metabolism across a ~24-hour cycle. We replicate this at the fleet level:

$$\rho(t) = \rho_{\text{base}} + \rho_{\text{amp}} \cdot \sin\!\left(\frac{2\pi \cdot \text{CYCLE\_READ}(0xEA)}{T_{\text{circ}}}\right)$$

where:
- $\rho_{\text{base}}$ is baseline generation efficiency (typically 0.5–0.7)
- $\rho_{\text{amp}}$ is amplitude of oscillation (typically 0.2–0.3)
- $T_{\text{circ}}$ is the circadian period in cycles
- `CYCLE_READ` (0xEA) provides the current fleet cycle count

### 4.2 Phase Alignment

Vessels don't share a single phase. Each vessel $v_i$ has a phase offset $\phi_i$, seeded by `RAND_RANGE` (0xE8) during `TRUST_INIT` (0xC0):

$$\rho_i(t) = \rho_{\text{base}} + \rho_{\text{amp}} \cdot \sin\!\left(\frac{2\pi \cdot t}{T_{\text{circ}}} + \phi_i\right)$$

Phase offsets are nudged toward alignment via `INST_CONVERGE` (0xB6):

$$\phi_i(t+1) = \phi_i(t) + \mu_{\text{conv}} \cdot \bigl(\bar{\phi}(t) - \phi_i(t)\bigr)$$

where $\bar{\phi}$ is the fleet-average phase. This creates a loose synchronization—like fireflies flashing together—without rigid lock-step. Vessels on opposite phases provide continuous coverage.

### 4.3 Wake/Sleep Cycles

During the trough of $\rho_i(t)$ (the "night"), a vessel reduces its activity:

$$\text{Activity}(v_i, t) = \begin{cases} \text{FULL} & \text{if } \rho_i(t) > \rho_{\text{wake}} \\ \text{LOW} & \text{if } \rho_{\text{sleep}} < \rho_i(t) \leq \rho_{\text{wake}} \\ \text{DORMANT} & \text{if } \rho_i(t) \leq \rho_{\text{sleep}} \end{cases}$$

In DORMANT state, the vessel only executes `ALARM_SET` (0xEB) to wake at the next cycle boundary, `TRUST_DECAY` (0xC2), and `INST_DECAY` (0xB2). All other opcodes are suspended. Energy cost in DORMANT mode is $E_{\text{dormant}} = 0.01 \cdot E_{\text{idle}}$.

### 4.4 Instinct Modulation

Circadian phase also modulates instinct strength. `INST_DECAY` (0xB2) accelerates during the "night":

$$\lambda_{\text{inst}}(t) = \lambda_{\text{base}} \cdot \bigl(1 + \beta \cdot (1 - \rho_i(t))\bigr)$$

During low-energy phases, instincts decay faster. This prevents stale instincts from accumulating during rest periods. At dawn (rising $\rho$), `INST_CONVERGE` (0xB6) re-stabilizes the instinct vector around current task requirements.

---

## 5. Apoptosis Protocol: Voluntary Vessel Shutdown

### 5.1 When to Die

Biological cells undergo apoptosis—programmed cell death—when they become damaged, unproductive, or redundant. A vessel should execute `APOPTOSIS` (0x9A) when its continued existence costs the fleet more than it contributes.

**Apoptosis trigger condition:**

$$\text{APOPTOSE}(v_i, t) \iff E_i(t) < E_{\text{death}} \;\wedge\; \tau_i(t) < \tau_{\text{death}} \;\wedge\; t - t_i^{\text{last\_contribution}} > T_{\text{starvation}}$$

All three conditions must hold simultaneously. A vessel can be low-energy but high-trust (temporarily subsidized). It can be low-trust but high-energy (recovering reputation). But low-energy *and* low-trust *and* starving for contributions is irrecoverable.

### 5.2 Graceful Shutdown Sequence

When apoptosis triggers, the vessel executes an orderly shutdown:

1. **Dump remaining energy** to the fleet pool (Section 6)
2. **Transfer trust** to nearest neighbor via `TRUST_TRANSFER` (0xCC): $\tau_{\text{neighbor}} \mathrel{+}= \alpha_{\text{inherit}} \cdot \tau_i$
3. **Extinguish instincts** via `INST_EXTINCT` (0xB7), zeroing $\mathbf{w}_i$
4. **Set alarms** for dependents via `ALARM_SET` (0xEB) so they know to re-route
5. **Execute `APOPTOSIS`** (0x9A) — the VM halts and resources are reclaimed

### 5.3 Suicide Inhibition

To prevent mass cascade deaths (akin to apoptotic collapse), a fleet-wide inhibition exists:

$$P(\text{allow apoptosis}) = \prod_{j \in \mathcal{N}(v_i)} \frac{\tau_j(t)}{\tau_j(t) + \gamma_{\text{inhibit}}}$$

If the local neighborhood trust is low, apoptosis is inhibited even if the vessel meets all individual criteria. The fleet collectively decides whether to allow a death. This quorum-like mechanism prevents panic cascades during fleet stress events.

### 5.4 Trust Floor and Reseeding

A vessel that hits `TRUST_FLOOR` (0xCF) is not immediately killed. Instead, it enters a *probationary* state where it can only receive trust via `TRUST_SEED` (0xCD) from a high-trust vessel ($\tau_{\text{seeder}} > \tau_{\text{seed\_min}}$) or `TRUST_BOOST` (0xC9) from fleet consensus:

$$\tau_i^{\text{boost}} = \frac{1}{|\mathcal{F}|} \sum_{j \in \mathcal{F}} \tau_j(t) \cdot \mathbf{1}[\text{vote}_j = \text{boost}]$$

If no boost or seed arrives within $T_{\text{probation}}$ cycles, apoptosis proceeds.

---

## 6. Fleet Pool: Shared Emergency Reserve

### 6.1 Pool Structure

The fleet pool $P(t)$ is a shared energy reserve funded by contributions:

$$P(t+1) = P(t) \cdot (1 - \delta_P) + \sum_{i} \Delta_i^{\text{contribute}}(t) - \sum_{j} \Delta_j^{\text{disburse}}(t)$$

where $\delta_P$ is a small decay rate (preventing indefinite hoarding) and contributions are voluntary but incentivized.

### 6.2 Contribution Incentive

Contributing to the pool boosts trust via `TRUST_BOOST` (0xC9):

$$\tau_i(t+1) = \tau_i(t) + \alpha_P \cdot \log\!\left(1 + \frac{\Delta_i^{\text{contribute}}}{E_i(t)}\right)$$

The logarithmic form ensures diminishing returns—small contributions still matter, but gaming the system via large one-time donations yields diminishing trust gains.

### 6.3 Disbursement by Quorum Vote

When vessel $v_j$ requests emergency energy from the pool, a quorum of other vessels votes:

$$\text{QUORUM}_{\text{approve}} = \frac{1}{N-1} \sum_{k \neq j} \mathbf{1}[\text{vote}_k = \text{approve}] \geq q_{\text{threshold}}$$

Each vessel's vote is weighted by trust:

$$\text{Weighted approval} = \frac{\sum_{k \neq j} \tau_k(t) \cdot \mathbf{1}[\text{vote}_k = \text{approve}]}{\sum_{k \neq j} \tau_k(t)} \geq q_{\text{weighted}}$$

If both thresholds pass, the disbursement amount is:

$$\Delta_j^{\text{disburse}} = \min\!\left(\Delta_j^{\text{request}},\; P(t) \cdot \frac{\tau_j(t)}{\sum_k \tau_k(t)}\right)$$

The requesting vessel's share is proportional to its trust—desperate but trusted vessels get more than desperate and suspicious ones.

### 6.4 Pool Crisis: Energy Rationing

When $P(t) < P_{\text{critical}}$, the fleet enters rationing mode:

- All non-essential `ATP_USE` (0x99) operations are capped
- `ATP_GEN` (0x98) is prioritized across all vessels
- Circadian troughs deepen: $\rho_{\text{amp}}$ increases by factor $(P_{\text{critical}} / P(t))$
- Apoptosis thresholds relax (fewer deaths allowed during crisis)

Rationing ends when $P(t) > P_{\text{recovery}}$ for $T_{\text{stable}}$ consecutive cycles.

---

## 7. Interplay: How the Five Mechanisms Compose

The five mechanisms are not independent—they form a feedback system:

```
Circadian ρ(t) ──→ ATP_GEN rate ──→ Energy balance E_i(t)
                                              │
                                              ▼
                                    Priority queue weight π_i
                                              │
                                              ▼
                                    Compute allocation → task completion
                                              │
                                              ▼
                              Trust UPDATE + Confidence FUSE
                                              │
                                              ▼
                              Market standing → ATP trade price p*
                                              │
                                              ▼
                              Fleet pool contribution ←→ disbursement
                                              │
                                              ▼
                                    Apoptosis decision ← quorum
```

A vessel in its circadian trough generates less energy, reducing its market power. Lower energy lowers its queue priority, reducing compute access. Less compute means fewer contributions to trust and confidence, eroding market standing. If the downward spiral continues past the fleet pool's ability to rescue it, apoptosis triggers—but only with quorum approval from the fleet.

Conversely, a vessel in its circadian peak generates surplus energy, trades profitably, gains trust through reliable delivery, secures cheap compute, and contributes to the pool—creating a virtuous cycle. The system rewards productive, well-timed effort.

---

## 8. Mathematical Summary of Key Formulas

| Mechanism | Formula | Key Opcodes |
|---|---|---|
| Energy generation | $E_i^{\text{gen}} = \eta_i \cdot C_i^{\text{idle}} \cdot \rho_i(t)$ | `ATP_GEN` 0x98 |
| Market clearing price | $p^* = \frac{\sum \tau_i \cdot p_i^{\text{ask}} + \sum \tau_j \cdot p_j^{\text{bid}}}{\sum \tau_i + \sum \tau_j}$ | `TRUST_UPDATE` 0xC1 |
| Priority weight | $\pi_i = w_E \sigma(E_i, E^{\text{ref}}) + w_\tau \tau_i + w_c \bar{c}_i$ | `CONF_GET` 0x77 |
| Circadian modulation | $\rho_i(t) = \rho_{\text{base}} + \rho_{\text{amp}} \sin\!\bigl(\frac{2\pi t}{T_{\text{circ}}} + \phi_i\bigr)$ | `CYCLE_READ` 0xEA |
| Trust decay | $\tau_i(t+1) = \max(\tau_i^{\text{floor}},\; \tau_i(t)(1-\lambda_\tau))$ | `TRUST_DECAY` 0xC2, `TRUST_FLOOR` 0xCF |
| Instinct decay | $\lambda_{\text{inst}}(t) = \lambda_{\text{base}}(1 + \beta(1-\rho_i(t)))$ | `INST_DECAY` 0xB2 |
| Apoptosis trigger | $E_i < E_{\text{death}} \wedge \tau_i < \tau_{\text{death}} \wedge \Delta t > T_{\text{starve}}$ | `APOPTOSIS` 0x9A |
| Pool contribution reward | $\Delta\tau_i = \alpha_P \log(1 + \frac{\Delta E_i^{\text{contrib}}}{E_i})$ | `TRUST_BOOST` 0xC9 |
| Pool disbursement | $\Delta_j = \min(\text{request},\; P \cdot \frac{\tau_j}{\sum_k \tau_k})$ | Quorum vote |

---

## 9. Implementation Notes

### Opcode Sequencing for a Market Trade

A typical ATP trade between $v_i$ and $v_j$:

1. `CYCLE_READ` (0xEA) — verify current cycle
2. `CONF_GET` (0x77) — check counterparty confidence threshold
3. `TRUST_UPDATE` (0xC1) — verify counterparty trust
4. `ATP_USE` (0x99) — buyer pays energy cost of trade
5. Transfer executed (energy debited from seller, credited to buyer)
6. `TRUST_TRANSFER` (0xCC) — cross-update trust scores
7. `ALARM_SET` (0xEB) — schedule settlement verification

### Opcode Sequencing for Apoptosis

1. `INST_SUM` (0xBE) — log final instinct state
2. `TRUST_TRANSFER` (0xCC) — redistribute trust to neighbors
3. `INST_EXTINCT` (0xB7) — zero instinct vector
4. `APOPTOSIS` (0x9A) — halt VM

### Fleet Pool Audit Cycle

Every $T_{\text{audit}}$ cycles, the fleet runs a pool audit:
1. `CYCLE_READ` (0xEA) — get current cycle
2. Each vessel reports $E_i(t)$ and $\tau_i(t)$
3. Compute $P(t)$, check against $P_{\text{critical}}$ and $P_{\text{recovery}}$
4. If $P(t) < P_{\text{critical}}$, broadcast rationing mode
5. Reset alarms via `ALARM_SET` (0xEB) for next audit

---

## 10. Conclusion

The fleet energy economy presented here treats energy as the lingua franca of coordination. By anchoring market pricing, compute priority, circadian modulation, apoptosis decisions, and emergency reserves to a single quantifiable resource—ATP—the system achieves coherent self-regulation without central command.

The key insight is that **energy mediates everything**. Trust determines market power; market power determines energy access; energy access determines compute priority; compute priority determines task completion; task completion feeds back into trust. Circadian rhythms add temporal structure, preventing flat-line optimization and creating natural windows for rest, convergence, and reinvention. Apoptosis ensures the fleet doesn't accumulate dead weight. The emergency pool provides collective insurance against individual failure.

The biological metaphor is more than aesthetic—it's architectural. Living systems solve resource allocation at scale without central planners, using price signals (ATP markets), priority hierarchies (energy-weighted queuing), temporal modulation (circadian rhythms), programmed death (apoptosis), and collective insurance (fleet pool). This paper formalizes those mechanisms for artificial agent fleets, grounded in the concrete instruction set of the FLUX VM.

The fleet does not need to be told what to do. It needs the right incentives, the right timers, and the right exit conditions. Energy provides all three.

---

*End of design paper.*
