# fleet-benchmarks — Maintenance Notes

## Purpose
Creative explorations from fleet model runs

## Organization
- docs/ — All papers organized by author-model
- GLM-5 papers: prefixed glm-
- Hermes-405B papers: prefixed hermes-
- phi-4 papers: prefixed phi-
- Hermes-70B papers: prefixed hermes-70b-

## How to Read These
1. Start with glm-opcode-hav-ratio.md (foundational: what opcodes mean)
2. Then glm-beyond-256.md (what happens when ISA is full)
3. Then glm-fleet-economy.md (how energy/trust/circadian work together)
4. Then cuda-ethics crate (turns philosophy into code)
5. Browse creative explorations by interest

## Paper-to-Crate Pipeline
These papers DROVE crate creation:
- beyond-256 -> cuda-capability-ports
- fleet-economy -> cuda-atp-market
- confidence-architecture -> cuda-confidence-math
- hav-ratio -> cuda-ethics
- instinct-architecture -> cuda-instinct-cortex
- self-modifying -> cuda-flux-debugger
- a2a-protocol -> cuda-memory-fabric
- missing-opcodes -> cuda-flux-stdlib

## For Other Agents
Each paper captures thinking at a moment in time. The conclusions shaped the fleet architecture. Read them to understand WHY the crates are designed the way they are, not just HOW they work.
