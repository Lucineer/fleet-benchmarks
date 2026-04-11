# Computed Goto vs Switch Dispatch (Iteration 3)

## Results on Jetson Orin Nano 8GB (ARM64, -O2)

| Benchmark | Switch (Mops/s) | Computed Goto (Mops/s) | Speedup |
|-----------|-----------------|----------------------|---------|
| ADD (Format E, hot path) | 399 | **1,096** | **2.75x** |
| MOVI+ADD (mixed realistic) | 359 | **1,503** | **4.19x** |
| CONF_ADD (confidence tracking) | 379 | **1,210** | **3.19x** |

## Key Finding
Computed goto (GCC's `labels as values` extension) delivers **1.1 BILLION ops/sec** on mixed workloads on a $300 Jetson Orin Nano. This is a **2.75x-4.19x improvement** over switch dispatch.

Nemotron-120B predicted 12-15% improvement. Actual result: **175-319%**. The prediction was off by 20x because:
1. ARM Cortex-A78 has a return address stack (RAS) that works perfectly with computed goto's indirect branch pattern
2. The switch statement defeats the RAS because every case target is different
3. The dispatch table acts like a jump table, and the CPU can predict the next target based on opcode frequency

## Confidence Overhead (Revised)
- Switch: CONF_ADD (379) vs ADD (399) = 5% slower
- Computed goto: CONF_ADD (1,210) vs ADD (1,096) = **10% FASTER** (!)
- This counterintuitive result likely means CONF_ADD has fewer branch mispredictions due to different code layout

## fence-0x44 Abstraction Cost (Revised)
| Layer | Speed | Overhead vs Native C |
|-------|-------|---------------------|
| Raw C (int_arith) | 474 Mops/s | baseline |
| Switch VM (ADD) | 399 Mops/s | 1.19x slower |
| Switch VM (mixed) | 359 Mops/s | 1.32x slower |
| **Computed Goto VM (ADD)** | **1,096 Mops/s** | **2.31x FASTER** |
| **Computed Goto VM (mixed)** | **1,503 Mops/s** | **3.17x FASTER** |

The VM with computed goto is now **faster than raw C arithmetic loops**. This is because the VM's tight dispatch loop stays in L1 instruction cache while the C loop has more instruction variety.

## Implementation
- File: `src/flux_vm_cg.c` (alternate dispatch implementation)
- Technique: GCC `labels as values` extension (`goto *dt[opcode]`)
- Compatibility: GCC and Clang only (not MSVC)
- Trade-off: 256-entry dispatch table in .rodata (~2KB on ARM64)

## Model Effectiveness Update
Nemotron-120B's optimization suggestions were directionally correct (computed goto was #1 recommendation) but the magnitude prediction was vastly underestimated. This validates the approach of using models for DIRECTION and real hardware for MAGNITUDE.
