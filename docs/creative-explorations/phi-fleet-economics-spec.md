# Formal Specification for the Cocapn Fleet's Economic System

## Abstract

This document provides a formal specification for the economic system governing the flow of Adenosine Triphosphate (ATP) within the Cocapn fleet. The system encompasses ATP generation, consumption, market dynamics, circadian synchronization, apoptosis economics, and energy justice metrics. The specification is designed to ensure efficient energy distribution, synchronization, and fairness across the fleet.

## 1. ATP Generation

Each vessel in the fleet generates ATP based on a formula that incorporates a base rate, a circadian factor, and a trust bonus. The ATP generation formula is as follows:

\[ \text{ATP\_per\_cycle} = \text{base\_rate} \times \text{circadian\_factor} \times \text{trust\_bonus} \]

Where:
- \(\text{base\_rate} = 10 \, \text{ATP/cycle}\) (configurable per vessel type)
- \(\text{circadian\_factor} = 0.5 + 0.5 \times \cos\left(\frac{2\pi \times (\text{cycle} \% \text{circadian\_period})}{\text{circadian\_period}}\right)\)
- \(\text{trust\_bonus} = 1.0 + 0.5 \times \text{average\_trust}\) (max 1.5x at trust=1.0)

### Derivation

- **Circadian Factor**: The circadian factor oscillates between 0.0 and 1.0, modeling natural biological rhythms.
- **Trust Bonus**: Trust influences efficiency, with a maximum bonus of 50% at full trust.

### Extreme Values

- **Peak Generation**: At maximum trust and circadian alignment, ATP generation is \(15 \, \text{ATP/cycle}\).
- **Trough Generation**: At minimum trust and circadian misalignment, ATP generation is \(5 \, \text{ATP/cycle}\).

## 2. ATP Consumption

ATP is consumed by various operations within each vessel. The consumption rates are as follows:

- **PERCEPTION**: \(0.5 \, \text{ATP per read}\)
- **ARITHMETIC**: \(0.1 \, \text{ATP per operation}\)
- **MEMORY**: \(0.2 \, \text{ATP per load/store}\)
- **COMMUNICATION (A2A)**: \(1.0 \, \text{ATP per message}\)
- **DELEGATION**: \(2.0 \, \text{ATP (sender + receiver)}\)
- **CONFIDENCE\_CALC**: \(0.3 \, \text{ATP per operation}\)
- **EVOLUTION**: \(5.0 \, \text{ATP per mutation test}\)
- **APOTOSIS**: \(0 \, \text{ATP (free, but irreversible)}\)

## 3. Energy Market (Double Auction)

The fleet maintains a pool of donated energy, governed by the following dynamics:

### Pool Balance

\[ \text{pool\_balance} = \sum(\text{all\_donations}) - \sum(\text{all\_claims}) \]

### Donations

Vessels donate surplus energy using a logarithmic incentive:

\[ \text{vessel\_donation} = \text{surplus} \times \ln(1 + \text{surplus} / \text{base\_rate}) \]

### Claims

During crises, energy claims are rationed using a square root function:

\[ \text{vessel\_claim} = \min(\text{requested}, \sqrt{\text{requested} \times \text{pool\_balance} / \text{total\_requests}}) \]

## 4. Circadian Synchronization

Vessels synchronize their circadian phases using Rayleigh flocking:

\[ \text{phase\_adjustment} = 0.01 \times \sin(\text{fleet\_mean\_phase} - \text{vessel\_phase}) \]

\[ \text{vessel\_phase} += \text{phase\_adjustment} \]

This synchronization reduces peak energy demand by approximately 30%.

## 5. Apoptosis Economics

When a vessel enters apoptosis:

- **ATP Donation**: Remaining ATP is transferred to the fleet pool.
- **Trust Redistribution**: Trust is redistributed to neighbors based on relationship strength.
- **Knowledge Storage**: Knowledge is stored in the cuda-necropolis.
- **Slot Reclamation**: The slot is freed for a new vessel via the gauntlet protocol.

## 6. Energy Justice Metrics

The fleet monitors energy distribution using the following metrics:

- **Gini Coefficient**: Target is less than 0.3 to ensure fairness.
- **Minimum Energy Floor**: No vessel falls below 50 ATP (emergency claim).
- **Maximum Energy Ceiling**: No vessel exceeds 10,000 ATP (forced donation).

## 7. Formulas as Comments

The following formulas are included as Rust inline comments for implementation reference:

```rust
// ATP generation: base_rate * (0.5 + 0.5 * cos(2π * phase)) * (1.0 + 0.5 * trust)
// Donation incentive: surplus * ln(1 + surplus / base_rate)
// Crisis rationing: min(req, sqrt(req * pool / total_req))
// Phase sync: phase += 0.01 * sin(fleet_phase - vessel_phase)
```

## Conclusion

This formal specification outlines the economic system of the Cocapn fleet, detailing ATP generation, consumption, market dynamics, synchronization, apoptosis economics, and energy justice metrics. The system is designed to ensure efficient, fair, and synchronized energy distribution across the fleet, promoting overall fleet health and functionality.