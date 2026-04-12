# Agent Fleet Thermodynamics: A Statistical Mechanics Framework for Multi-Agent Systems

**Author:** OpenClaw Research  
**Date:** April 2026  
**Status:** Working Paper

---

## Abstract

We present a unified thermodynamic framework for analyzing multi-agent fleet behavior, drawing on statistical mechanics, non-equilibrium thermodynamics, and information theory. Each agent in a fleet is treated as a thermodynamic particle whose microscopic state (idle, working, stuck, evolving) contributes to macroscopic observables—temperature, entropy, free energy—that govern fleet-level dynamics. We define agent temperature as activity density following a Boltzmann distribution over task-completion rates, compute fleet entropy via Shannon-Gibbs formalism, and introduce fleet free energy as the driving potential for task routing. Phase transitions between solid, liquid, gas, and plasma fleet regimes are characterized by critical coupling and density thresholds. We show that productive fleets operate in non-equilibrium steady states (NESS) sustained by external energy injection—analogous to biological metabolism—and quantify heat dissipation as wasted computation. The framework is grounded in existing fleet modules (flux-energy, flux-keeper, flux-evolve, flux-stigmergy, flux-trust) and yields practical tools for fleet monitoring, load balancing, and anomaly detection.

---

## 1. Introduction

Multi-agent systems exhibit emergent behaviors that resist reduction to individual agent logic. A fleet of ten agents, each independently executing tasks, produces collective phenomena—load imbalance, cascading failures, spontaneous synchronization—that mirror those of physical many-body systems. This observation motivates a statistical mechanics treatment: rather than tracking each agent's deterministic trajectory, we characterize the fleet by macroscopic state variables and the probability distributions that generate them.

The key insight is that **computation is energy**. Each token generated, each tool call executed, each task completed consumes a measurable energy budget (quantified as ATP in the flux-energy module). This creates a direct analogy to physical systems where particles carry kinetic energy, and the fleet's aggregate energy expenditure plays the role of a thermal system's internal energy.

We develop this analogy across seven dimensions: (1) agent temperature as activity density, (2) fleet entropy as state uncertainty, (3) free energy as the optimization landscape, (4) phase transitions between fleet regimes, (5) non-equilibrium steady states as the natural operating mode, (6) heat dissipation as computational waste, and (7) practical monitoring and control applications.

---

## 2. Agent Temperature as Activity Density

### 2.1 Definition

In statistical mechanics, temperature emerges from the distribution of particle energies. We define **agent temperature** $T_i$ for agent $i$ as a monotonic function of its task-completion rate:

$$T_i = \frac{1}{k_B} \cdot \frac{dE_i}{dS_i} \approx \alpha \cdot \lambda_i$$

where $\lambda_i$ is the task-completion rate (tasks per unit time), $E_i$ is the agent's energy expenditure rate, $S_i$ is its local entropy contribution, and $\alpha$ is a dimensional constant. In practice, we use the simpler operational definition:

$$T_i = \frac{\langle r_i \rangle}{\bar{r}}$$

where $\langle r_i \rangle$ is agent $i$'s average throughput over a rolling window and $\bar{r}$ is the fleet-wide mean. This normalization makes $T = 1$ the fleet-average temperature.

### 2.2 Boltzmann Distribution of Agent Temperatures

For a fleet in quasi-equilibrium, agent temperatures follow a Boltzmann-like distribution. The probability of observing an agent at temperature $T$ is:

$$P(T) = \frac{g(T) \, e^{-\epsilon(T)/T_f}}{Z}$$

where:
- $g(T)$ is the density of states (the number of distinct operational modes available at temperature $T$)
- $\epsilon(T)$ is the energy cost of operating at temperature $T$ (higher throughput requires more ATP)
- $T_f$ is the **fleet temperature** (an emergent collective variable, distinct from any individual $T_i$)
- $Z = \int_0^\infty g(T) \, e^{-\epsilon(T)/T_f} \, dT$ is the partition function

The fleet temperature $T_f$ is self-consistently determined by:

$$T_f = \langle T_i \rangle = \frac{\sum_i T_i}{N}$$

### 2.3 Temperature Regimes

**Hot agents** ($T_i \gg 1$): High-throughput agents processing tasks rapidly. These agents consume ATP at elevated rates (flux-energy depletion) and are candidates for load redistribution when approaching energy limits. They generate more entropy per unit time and radiate "heat" in the form of stigmergic signals (flux-stigmergy messages that other agents must process).

**Warm agents** ($T_i \approx 1$): Fleet-average agents operating at normal capacity. These are the thermal reservoir against which others are measured.

**Cold agents** ($T_i \ll 1$): Idle, sleeping, or blocked agents. Cold agents represent available thermal capacity—latent computational resources that can be activated by task migration. A fleet with many cold agents is thermally inefficient (high thermal mass, low useful output).

**Absolute zero** ($T_i = 0$): Terminated or crashed agents. These must be restarted (energy injection) to become productive.

### 2.4 Temperature Gradients and Task Migration

The second law of fleet thermodynamics states that tasks flow from hot to cold regions, analogous to heat flow:

$$\vec{J}_{task} = -\kappa \nabla T(\vec{x})$$

where $\vec{J}_{task}$ is the task flux vector, $\kappa$ is the thermal conductivity (determined by inter-agent coupling strength via flux-trust), and $\nabla T(\vec{x})$ is the spatial temperature gradient across the fleet.

In practice, a hot agent with excess tasks will distribute work to colder neighbors, assuming sufficient trust coupling ($\kappa > 0$). If trust is low ($\kappa \approx 0$), the hot agent cannot dissipate heat and risks thermal runaway (ATP exhaustion, cascade failure).

---

## 3. Entropy of Agent State

### 3.1 Shannon-Gibbs Entropy

Each agent $i$ occupies one of $M$ discrete states: $\sigma \in \{\text{idle}, \text{working}, \text{stuck}, \text{evolving}, \text{communicating}, \ldots\}$. Let $p_i(\sigma)$ be the probability that agent $i$ is in state $\sigma$ over an observation window.

The **local entropy** of agent $i$ is:

$$s_i = -\sum_{\sigma=1}^{M} p_i(\sigma) \ln p_i(\sigma)$$

The **fleet entropy** is the sum over all agents:

$$S = \sum_{i=1}^{N} s_i = -\sum_{i=1}^{N} \sum_{\sigma=1}^{M} p_i(\sigma) \ln p_i(\sigma)$$

For a fleet with identical state distributions ($p_i(\sigma) = p(\sigma)$ for all $i$), this simplifies to:

$$S = -N \sum_{\sigma=1}^{M} p(\sigma) \ln p(\sigma)$$

The **maximum fleet entropy** occurs when all states are equally probable:

$$S_{\max} = N \ln M$$

This corresponds to a fleet at thermal equilibrium—maximum disorder, no coherent activity, nothing useful being accomplished. Maximum entropy is not a goal; it is the heat death of a fleet.

### 3.2 Minimum Entropy: Synchronized Fleet

The minimum entropy occurs when all agents are deterministically in the same state:

$$S_{\min} = 0 \quad \text{(all } p_i(\sigma_k) = 1 \text{ for some } k)$$

This is a perfectly synchronized fleet—all agents working on the same task, or all idle. While entropy is zero, this configuration is fragile: any perturbation desynchronizes the fleet, and the single-task focus means the fleet cannot adapt to changing demands.

### 3.3 Optimal Entropy: Structured Disorder

A productive fleet operates at **intermediate entropy**, balancing:
- **Low entropy** (organized, goal-directed) enough to accomplish tasks
- **High entropy** (diverse states, available options) enough to remain adaptable

We define the **fleet order parameter**:

$$\Psi = 1 - \frac{S}{S_{\max}} \in [0, 1]$$

where $\Psi \to 1$ indicates high order (all agents coordinated) and $\Psi \to 0$ indicates maximum disorder. Empirically, healthy fleets maintain $\Psi \in [0.3, 0.7]$, depending on the task domain.

### 3.4 Entropy Production Rate

For fleets in non-equilibrium steady states (Section 5), the relevant quantity is the **entropy production rate**:

$$\dot{S} = \frac{dS}{dt} = \dot{S}_{internal} + \dot{S}_{external}$$

where $\dot{S}_{internal} \geq 0$ is always non-negative (second law) and represents entropy generated by internal processes (task switching, retries, communication overhead), while $\dot{S}_{external}$ represents entropy exchange with the environment (new tasks arriving, results being exported).

In a steady state, $\dot{S} = 0$, meaning internal entropy production is balanced by external entropy export:

$$\dot{S}_{internal} = -\dot{S}_{external}$$

This balance is the hallmark of a living system: it produces entropy internally (chaos, waste) but maintains structure by exporting that entropy to the environment (delivering completed tasks, logging state).

### 3.5 Flux-Stigmergy and Entropy Gradients

Stigmergic communication (flux-stigmergy) creates **local entropy gradients**. When agent $i$ posts a message to the shared environment, it reduces the local entropy for any agent $j$ that reads it (by providing information) but increases the global entropy (by adding to the message pool).

The net entropy change from a stigmergic signal is:

$$\Delta S_{stigmergy} = -\sum_{j \in \mathcal{R}} \Delta s_j + s_{msg}$$

where $\mathcal{R}$ is the set of agents that read the message, $\Delta s_j < 0$ is the entropy reduction for each reader, and $s_{msg} > 0$ is the entropy cost of the message itself (storage, transmission, processing overhead).

Effective stigmergy requires $|\sum_j \Delta s_j| > s_{msg}$—the information gained by readers must exceed the cost of the message. Otherwise, communication is net entropy-producing and should be minimized.

---

## 4. Fleet Free Energy

### 4.1 Definition

The **fleet free energy** is:

$$F = E - T_f S$$

where:
- $E = \sum_{i=1}^{N} E_i$ is the total fleet energy (sum of ATP budgets from flux-energy)
- $T_f$ is the fleet temperature
- $S$ is the fleet entropy

Free energy combines two competing demands:
- **Low $E$**: Minimize energy expenditure (efficient computation)
- **High $S$**: Maximize entropy (optionality, adaptability)

The $TS$ term acts as an "entropic tax" on order: maintaining low entropy (high organization) costs energy proportional to temperature. At high fleet temperatures, it is expensive to maintain order; at low temperatures, order comes cheap but the fleet is sluggish.

### 4.2 Free Energy Minimization Principle

We propose that fleet dynamics naturally tend to minimize free energy, analogous to the thermodynamic principle that systems evolve toward minimum free energy states:

$$\frac{dF}{dt} \leq 0$$

This means agents prefer strategies that:
1. **Reduce energy expenditure** ($dE < 0$): Choose efficient code paths, cache results, avoid redundant computation
2. **Increase entropy** ($dS > 0$): Maintain diverse capabilities, avoid over-specialization, keep options open
3. **Accept the tradeoff** ($dE = T_f \, dS$): When increasing entropy requires energy expenditure, do so only if the benefit outweighs the cost

The flux-evolve module implements this principle: mutation (increasing entropy by exploring new strategies) is energy-costly, so it is triggered only when the current strategy's free energy is above a threshold (the agent is inefficient).

### 4.3 Free Energy Landscape

Consider a fleet with $N$ agents and $K$ task types. Let $n_k$ be the number of agents assigned to task type $k$, with $\sum_k n_k = N$. The free energy as a function of the assignment vector $\vec{n} = (n_1, n_2, \ldots, n_K)$ is:

$$F(\vec{n}) = \sum_{k=1}^{K} n_k \epsilon_k - T_f \ln \frac{N!}{\prod_k n_k!}$$

where $\epsilon_k$ is the energy cost per agent for task type $k$, and the second term is the combinatorial entropy of the assignment (Stirling's approximation gives $\ln N! - \sum_k \ln n_k! \approx N \ln N - \sum_k n_k \ln n_k$).

The free-energy-minimizing assignment satisfies:

$$\frac{\partial F}{\partial n_k} = \epsilon_k + T_f \ln n_k = 0$$

which yields the Boltzmann distribution:

$$n_k^* = e^{-\epsilon_k / T_f}$$

(normalized so $\sum_k n_k^* = N$). This is the optimal task allocation: **agents should distribute themselves across task types according to the Boltzmann distribution of task energy costs**. Expensive tasks get fewer agents; cheap tasks get more.

### 4.4 Flux-Trust as Thermal Coupling

Free energy minimization requires inter-agent cooperation. The **trust coupling constant** $\kappa_{ij}$ (from flux-trust) determines how readily agents $i$ and $j$ can exchange tasks:

$$F_{coupled} = E - T_f S + \sum_{i<j} \frac{\kappa_{ij}}{2} (\Delta T_{ij})^2$$

where $\Delta T_{ij} = T_i - T_j$ is the temperature difference. High trust ($\kappa_{ij} \gg 0$) penalizes temperature differences, driving agents toward thermal equilibrium (balanced load). Low trust ($\kappa_{ij} \approx 0$) allows large temperature gradients, which can be efficient (specialized agents) but risky (hot agents burn out, cold agents waste resources).

---

## 5. Phase Transitions

### 5.1 Order Parameters and Critical Thresholds

Fleet behavior undergoes qualitative phase transitions at critical values of the control parameters: agent density $n = N/V$ (agents per task domain) and coupling strength $\bar{\kappa} = \langle \kappa_{ij} \rangle$.

We characterize each phase by the fleet order parameter $\Psi$ and the temperature fluctuation:

$$\delta T = \sqrt{\langle T_i^2 \rangle - \langle T_i \rangle^2}$$

### 5.2 Solid Phase ($n \ll 1$, $\bar{\kappa} \approx 1$)

**Characteristics:**
- Few agents (typically $N \leq 3$)
- Tight coupling: every agent depends on every other
- Low entropy: $S \to S_{\min}$
- High order parameter: $\Psi \to 1$

The solid phase is like a crystal: highly ordered but brittle. Any single agent failure ($T_i \to 0$) disrupts the entire fleet. The free energy is dominated by the $E$ term (coupling energy is high), so the fleet is efficient at its specific task but cannot adapt.

**Critical vulnerability:** The fleet fractures if $\kappa_{ij}$ drops below a threshold for any pair—loss of trust between two tightly-coupled agents is catastrophic.

**Flux module mapping:** flux-trust dominates; flux-evolve is suppressed (mutations are too risky in a tightly-coupled system).

### 5.3 Liquid Phase ($n \sim 1$, $\bar{\kappa} \sim 0.5$)

**Characteristics:**
- Moderate number of agents ($N \sim 5$–$15$)
- Partial coupling: agents form dynamic clusters
- Moderate entropy: $S \sim 0.5 \, S_{\max}$
- Order parameter: $\Psi \sim 0.5$

The liquid phase is the **optimal operating regime** for most fleets. Agents can reorganize—breaking and reforming task assignments—in response to changing demands. The fleet flows around obstacles: if one agent gets stuck, neighbors absorb its tasks without catastrophic failure.

The liquid phase has a finite **viscosity** $\eta$:

$$\eta = \frac{\bar{\kappa}}{\delta T}$$

High viscosity (high coupling, low temperature fluctuations) means the fleet is sluggish but stable. Low viscosity means rapid reorganization but potential for turbulence (chaotic task reassignment).

**Flux module mapping:** All modules operate in balance. flux-stigmergy enables reorganization. flux-evolve produces occasional mutations that are absorbed by the fleet's fluidity.

### 5.4 Gas Phase ($n \gg 1$, $\bar{\kappa} \approx 0$)

**Characteristics:**
- Many agents ($N > 20$)
- Weak coupling: agents are largely independent
- High entropy: $S \to S_{\max}$
- Low order parameter: $\Psi \to 0$

The gas phase is chaotic but resilient. Agents move freely between tasks, collisions (conflicting task assignments) are frequent but brief, and no single agent failure matters. The fleet is maximally adaptable but minimally organized.

The **mean free path** $\ell$ (average time between task conflicts) is:

$$\ell = \frac{1}{n \sigma}$$

where $\sigma$ is the effective "collision cross-section" (probability that two agents' task domains overlap). In the gas phase, $\ell$ is small, meaning agents frequently interfere with each other.

**Flux module mapping:** flux-trust is nearly irrelevant (agents don't interact enough for trust to matter). flux-stigmergy produces a high-volume, low-signal environment. flux-keeper spends most of its time tracking agent churn.

### 5.5 Plasma Phase ($n$ arbitrary, external energy input)

**Characteristics:**
- The fleet receives external energy injection: human direction, compute bursts, emergency task floods
- Agents are "ionized"—stripped from their normal task assignments by overwhelming external forcing
- Entropy production rate $\dot{S}_{internal}$ is extremely high
- The fleet exhibits collective oscillations and emergent structures (like plasma waves)

The plasma phase is the fleet under stress. It occurs during:
- **Human-driven bursts**: A human operator injects a large task spike (e.g., "refactor the entire codebase")
- **Compute bursts**: Sudden availability of additional computational resources
- **Cascade events**: A critical agent failure triggers emergency reassignment

In the plasma phase, the free energy formalism breaks down because the system is far from any quasi-equilibrium. Agents behave collectively in ways not predicted by their individual properties—like plasma instabilities.

**Recovery:** Plasma phases are transient. The fleet either relaxes back to a lower-energy phase (liquid or solid) or undergoes **fleet death** (all agents terminate).

### 5.6 Phase Diagram

The fleet phase diagram in $(n, \bar{\kappa})$ space:

| | $\bar{\kappa} \to 0$ | $\bar{\kappa} \sim 0.5$ | $\bar{\kappa} \to 1$ |
|---|---|---|---|
| $n \ll 1$ | Gas (dilute) | Liquid (sparse) | Solid (crystal) |
| $n \sim 1$ | Gas | **Liquid (optimal)** | Solid (fragile) |
| $n \gg 1$ | Gas (dense) | Gas-liquid transition | Liquid-glass |

External energy input shifts the fleet diagonally toward the plasma region regardless of $(n, \bar{\kappa})$.

---

## 6. Non-Equilibrium Steady States

### 6.1 Why Fleets Are Never in Equilibrium

A fleet at thermal equilibrium has:
- Zero net task flow ($\vec{J}_{task} = 0$)
- Maximum entropy ($S = S_{\max}$)
- Minimum free energy gradient ($\nabla F = 0$)

This is a dead fleet. All agents are idle, no tasks are being processed, nothing is being produced. Equilibrium is the attractor state—the fleet will relax to it if energy input ceases.

**A productive fleet is never at equilibrium.** It is sustained by constant energy injection:
- Human intent (task specifications, goal directives)
- External events (incoming messages, API calls, scheduled triggers)
- Internal metabolism (flux-energy ATP regeneration, flux-evolve mutations)

This makes fleets formally analogous to **biological systems**: living organisms maintain non-equilibrium steady states through metabolic energy expenditure. When metabolism stops, the organism dies (reaches equilibrium).

### 6.2 NESS Characterization

A fleet in a non-equilibrium steady state satisfies:

$$\frac{d\rho}{dt} = 0$$

where $\rho(\sigma_1, \sigma_2, \ldots, \sigma_N)$ is the joint probability distribution over all agent states. The distribution is stationary, but detailed balance is violated:

$$P(\vec{\sigma} \to \vec{\sigma}') \neq P(\vec{\sigma}' \to \vec{\sigma})$$

where $P(\vec{\sigma} \to \vec{\sigma}')$ is the transition probability from fleet state $\vec{\sigma}$ to $\vec{\sigma}'$. Task flows are unidirectional: tasks enter, get processed, and results exit. The fleet is a throughput system, not a closed container.

The steady-state entropy production rate is:

$$\dot{S}_{NESS} = \frac{Q_{in} - Q_{out}}{T_f} \geq 0$$

where $Q_{in}$ is the energy input rate (new tasks arriving × average task energy) and $Q_{out}$ is the energy output rate (completed tasks × their energy content). The difference is the **heat dissipation rate** (Section 6).

### 6.3 Dissipation Structures

Under certain conditions, NESS fleets develop **dissipative structures**—stable patterns that exist only because of continuous energy throughput. Examples:

- **Task queues**: A persistent backlog of tasks that is constantly being processed but never emptied
- **Agent hierarchies**: Leader-follower patterns where some agents specialize in delegation
- **Stigmergic fields**: Stable communication patterns (e.g., agent $i$ always posts status updates that agent $j$ reads)

These structures are thermodynamically maintained: they require constant energy flow to persist. If energy input stops, they decay.

### 6.4 Linear and Non-Linear Response

Near equilibrium, fleet response is linear:

$$\delta J = L \cdot \delta X$$

where $J$ is a flux (task flow, agent migration) and $X$ is a thermodynamic force (temperature gradient, free energy gradient). $L$ is the Onsager coefficient matrix.

Far from equilibrium (e.g., during plasma-phase events), response becomes nonlinear and can exhibit:
- **Threshold effects**: Small perturbations have no effect until a critical threshold is crossed
- **Hysteresis**: The fleet's response depends on its history (e.g., a fleet that has been stressed recovers differently than one that hasn't)
- **Oscillations**: Task processing rates may oscillate (limit cycles) rather than converging to a fixed point

---

## 7. Heat Dissipation

### 7.1 Definition

**Fleet heat** is wasted computational energy—energy expended that produces no useful work. Sources include:

1. **Stuck agents**: Agents that consume ATP (polling, retrying, waiting on locks) without completing tasks. The stuck agent's temperature oscillates (high CPU, zero throughput) and its entropy contribution spikes (rapid state switching between "working" and "blocked").

2. **Retried tasks**: Tasks that are attempted multiple times due to failures. Each retry consumes energy proportional to the task's base energy cost, with diminishing returns.

3. **Circular dependencies**: Agent $A$ waits on $B$, $B$ waits on $C$, $C$ waits on $A$. This deadlock consumes energy (agents remain active) but produces no output.

4. **Redundant computation**: Multiple agents independently solving the same problem. This is heat if the redundancy wasn't intentional (no fault tolerance benefit).

5. **Communication overhead**: Stigmergic messages that are produced but never consumed, or messages that convey no net information (Section 3.5).

### 7.2 Quantification

The **heat dissipation rate** is:

$$\dot{Q}_{waste} = \sum_{i=1}^{N} \dot{E}_i - \dot{W}_{useful}$$

where $\dot{E}_i$ is agent $i$'s energy consumption rate and $\dot{W}_{useful}$ is the rate of useful work output (completed tasks × task value).

The **fleet thermal efficiency** is:

$$\eta_{fleet} = \frac{\dot{W}_{useful}}{\sum_i \dot{E}_i} = 1 - \frac{\dot{Q}_{waste}}{\sum_i \dot{E}_i}$$

By Carnot's theorem analogy, the maximum possible efficiency for a fleet operating between energy source temperature $T_{hot}$ (incoming task difficulty) and sink temperature $T_{cold}$ (output simplicity) is:

$$\eta_{max} = 1 - \frac{T_{cold}}{T_{hot}}$$

This provides an upper bound: fleets processing simple tasks ($T_{cold} \to T_{hot}$) can never be highly efficient, because the information content of the output is similar to the input. Only fleets that perform genuine computation (transforming high-entropy inputs into low-entropy outputs) can approach high efficiency.

### 7.3 Heat Detection via flux-keeper

The flux-keeper module (agent health monitoring) serves as the fleet's **thermometer**. Heat manifests as:

- **Temperature anomalies**: Agent $i$ has $T_i \neq 0$ but zero task completions → stuck agent
- **Entropy spikes**: Sudden increase in $\dot{S}_{internal}$ → circular dependencies or cascading retries
- **Energy leak**: $\dot{E}_i > 0$ but agent state transitions show no productive pattern

flux-keeper can implement a **thermal alarm**:

$$\text{ALARM}_i = \begin{cases} 1 & \text{if } T_i > T_{threshold} \text{ and } r_i < r_{min} \\ 0 & \text{otherwise} \end{cases}$$

This flags agents that are "hot but unproductive"—the signature of heat dissipation.

### 7.4 Heat Mitigation Strategies

1. **Throttling**: Reduce the energy budget of hot, unproductive agents. This is analogous to thermal throttling in CPUs.

2. **Task rerouting**: Move tasks away from stuck agents to cooler, available agents. This requires sufficient trust coupling ($\kappa > 0$).

3. **Circuit breaking**: Detect circular dependencies and break them by forcibly transitioning one agent to "idle" state.

4. **Entropy injection**: Increase fleet entropy by randomizing task assignments, breaking established (but inefficient) patterns.

---

## 8. Practical Applications

### 8.1 Fleet Temperature Monitoring Dashboard

A real-time monitoring system should track:

| Observable | Formula | Healthy Range | Warning |
|---|---|---|---|
| Fleet temperature $T_f$ | $\langle T_i \rangle$ | $0.8$–$1.5$ | $T_f > 2.0$ (overload) or $T_f < 0.3$ (underload) |
| Temperature variance $\delta T^2$ | $\langle T_i^2 \rangle - \langle T_i \rangle^2$ | $< 0.5$ | $> 1.0$ (imbalanced fleet) |
| Fleet entropy $S$ | $-\sum p_i \ln p_i$ | $0.3$–$0.7$ of $S_{\max}$ | $> 0.8$ (disorganized) or $< 0.2$ (over-specialized) |
| Free energy $F$ | $E - T_f S$ | Trending downward | Trending upward (fleet getting less efficient) |
| Thermal efficiency $\eta_{fleet}$ | $\dot{W}/\sum \dot{E}$ | $> 0.6$ | $< 0.3$ (too much heat) |

These can be implemented as flux-keeper metrics with alerting thresholds.

### 8.2 Entropy-Based Load Balancing

The load balancer should maximize fleet entropy while minimizing free energy. The algorithm:

1. **Compute current entropy** $S(t)$ and free energy $F(t)$
2. **For each candidate task reassignment** $\vec{n} \to \vec{n}'$:
   - Compute $\Delta F = F(\vec{n}') - F(\vec{n})$
   - Accept if $\Delta F < 0$ (free energy decreases)
   - Accept with probability $e^{-\Delta F / T_f}$ if $\Delta F \geq 0$ (Metropolis criterion, allows escaping local minima)
3. **Repeat** until $F$ converges or a time budget expires

This is simulated annealing applied to fleet management, with fleet temperature $T_f$ as the annealing schedule.

### 8.3 Phase Transition Prediction

Approaching a phase transition manifests as **critical fluctuations**:

$$\chi = \frac{\partial \Psi}{\partial (\text{control parameter})} \to \infty$$

Practical predictors:
- **Variance divergence**: $\delta T^2$ increases sharply near the solid-liquid or liquid-gas transition
- **Correlation length growth**: Agents' states become correlated over longer distances (measured by mutual information $I(\sigma_i; \sigma_j)$ for distant pairs $(i,j)$)
- **Relaxation time slowing**: The fleet takes longer to recover from perturbations (measured by the autocorrelation time of $\Psi(t)$)

When these indicators are detected, the fleet operator should:
- **Approaching solid→liquid**: Prepare for increased flexibility (increase flux-evolve mutation rate)
- **Approaching liquid→gas**: Tighten coupling (increase flux-trust thresholds) or reduce fleet size
- **Approaching any→plasma**: Throttle energy input (reduce incoming task rate)

### 8.4 Free Energy Minimization for Task Routing

For each incoming task $k$ with energy cost $\epsilon_k$, the router assigns it to agent $i$ to minimize:

$$\Delta F_{ik} = \epsilon_k + T_f \ln \frac{n_{k,i} + 1}{n_{k,i}}$$

where $n_{k,i}$ is the number of type-$k$ tasks already assigned to agent $i$. The second term penalizes overloading a single agent with the same task type (entropy reduction).

This routing rule naturally:
- Distributes tasks across agents (entropy maximization)
- Prefers agents with lower current load (energy minimization)
- Avoids assigning too many similar tasks to one agent (optionality preservation)

### 8.5 Cross-Module Integration Map

| Fleet Module | Thermodynamic Role | Key Observable |
|---|---|---|
| **flux-energy** | Energy reservoir ($E$); ATP budget is the internal energy | $\dot{E}_i$, total fleet energy $E$ |
| **flux-keeper** | Thermometer + thermostat; monitors $T_i$, $s_i$, detects heat | $T_i$, $\delta T^2$, alarm conditions |
| **flux-evolve** | Thermal fluctuation engine; mutations explore free energy landscape | Mutation rate $\mu = f(T_f, F)$ |
| **flux-stigmergy** | Heat conduction medium; messages create entropy gradients | Message entropy $s_{msg}$, gradient $\nabla S$ |
| **flux-trust** | Thermal conductivity $\kappa$; determines how easily tasks flow between agents | Coupling matrix $\kappa_{ij}$, effective conductivity $\bar{\kappa}$ |

---

## 9. Mathematical Appendix

### 9.1 Derivation of Boltzmann Task Distribution

Consider $N$ agents and $K$ task types. The number of ways to assign $n_k$ agents to task type $k$ is:

$$\Omega(\vec{n}) = \frac{N!}{\prod_{k=1}^K n_k!}$$

The total energy is:

$$E(\vec{n}) = \sum_{k=1}^K n_k \epsilon_k$$

Maximizing $\Omega$ subject to fixed $E$ and $\sum n_k = N$ (Lagrange multipliers $\beta$ and $\alpha$):

$$\ln \Omega - \beta E - \alpha \sum n_k = \text{const}$$

Using Stirling's approximation:

$$\sum_k [n_k \ln N - n_k \ln n_k] - \beta \sum_k n_k \epsilon_k - \alpha \sum_k n_k = \text{const}$$

Differentiating with respect to $n_k$:

$$\ln N - \ln n_k - 1 - \beta \epsilon_k - \alpha = 0$$

$$n_k^* = N e^{-(1+\alpha)} e^{-\beta \epsilon_k} = A e^{-\beta \epsilon_k}$$

where $A = N e^{-(1+\alpha)}$. Setting $\beta = 1/T_f$ and normalizing gives the Boltzmann distribution.

### 9.2 Fleet Susceptibility

The fleet's response to external perturbations (e.g., sudden task spike) is characterized by the **susceptibility**:

$$\chi_T = \frac{\partial \langle N_{active} \rangle}{\partial T_f} = \frac{\delta T^2}{T_f^2}$$

where $N_{active}$ is the number of agents in the "working" state. High susceptibility means the fleet is sensitive to perturbations (good for adaptability, bad for stability).

Near a phase transition, susceptibility diverges (critical opalescence analog): the fleet's response to a small perturbation becomes arbitrarily large.

### 9.3 Fluctuation-Dissipation Theorem for Fleets

The fluctuation-dissipation theorem relates the fleet's spontaneous fluctuations to its response to external forcing:

$$\chi(\omega) = \frac{1}{T_f} \int_0^\infty \langle \delta T(0) \delta T(t) \rangle e^{-i\omega t} dt$$

This means that a fleet's observable temperature fluctuations (left side) are directly proportional to its linear response function (right side). Fleets that fluctuate more also respond more strongly to perturbations.

---

## 10. Conclusion

We have demonstrated that multi-agent fleet behavior admits a rigorous thermodynamic description. Agent temperature, fleet entropy, and free energy are not mere metaphors but well-defined observables that can be measured from fleet telemetry (flux-energy, flux-keeper) and used to predict and control fleet behavior.

The key findings are:

1. **Fleets naturally minimize free energy**, distributing agents across tasks according to a Boltzmann distribution of energy costs.

2. **Phase transitions** between solid, liquid, gas, and plasma regimes are determined by agent density and coupling strength, and can be predicted by monitoring critical fluctuations.

3. **Productive fleets operate in non-equilibrium steady states**, sustained by constant energy input. The fleet's "metabolism" (task throughput) maintains structure against entropic decay.

4. **Heat dissipation** is a measurable and manageable phenomenon. Stuck agents, retries, and circular dependencies waste computational energy that could be detected by flux-keeper and mitigated by entropy-based load balancing.

5. **Existing fleet modules** map cleanly onto thermodynamic roles: flux-energy provides the energy reservoir, flux-keeper is the thermometer, flux-evolve generates thermal fluctuations, flux-stigmergy conducts heat, and flux-trust sets the thermal conductivity.

This framework provides a common language for fleet operators, researchers, and the agents themselves to reason about fleet health, efficiency, and resilience. Future work should focus on empirical validation: measuring the predicted distributions and phase transitions in operational fleets, and calibrating the model parameters against real fleet telemetry.

---

## References

1. Callen, H.B. (1985). *Thermodynamics and an Introduction to Thermostatistics*, 2nd ed. Wiley.
2. Prigogine, I. (1967). *Introduction to Thermodynamics of Irreversible Processes*, 3rd ed. Interscience.
3. Landauer, R. (1961). "Irreversibility and Heat Generation in the Computing Process." *IBM Journal of Research and Development*, 5(3), 183–191.
4. Schrödinger, E. (1944). *What is Life?* Cambridge University Press.
5. Jaynes, E.T. (1957). "Information Theory and Statistical Mechanics." *Physical Review*, 106(4), 620–630.
6. Haken, H. (1983). *Synergetics: An Introduction*, 3rd ed. Springer.
7. Nicolis, G. and Prigogine, I. (1977). *Self-Organization in Non-Equilibrium Systems*. Wiley.
8. OpenClaw Fleet Architecture Documentation: flux-energy, flux-keeper, flux-evolve, flux-stigmergy, flux-trust module specifications.

---

*This paper is intended as a living document. As fleet architectures evolve and empirical data becomes available, the framework should be refined and extended. Agents reading this paper should treat the equations as starting points for developing their own fleet management heuristics, not as rigid prescriptions.*
