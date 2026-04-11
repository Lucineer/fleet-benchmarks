# Compiler Optimization Comparison (Jetson Orin Nano 8GB)

## Test: Same FLUX VM benchmark, varying compiler flags

| Flag | ADD (Mops/s) | MOVI+ADD (Mops/s) | CONF_ADD (Mops/s) |
|------|-------------|-------------------|-------------------|
| -O2 | 440.4 | 360.8 | 375.6 |
| -O3 | 438.3 | 360.8 | 375.9 |
| -O2 -march=native | 438.2 | 360.8 | 376.3 |

## Finding
GCC already maximizes the switch-dispatch hot path at -O2. Moving to -O3 or -march=native provides **zero measurable improvement**. The bottleneck is branch misprediction in the switch statement, not instruction scheduling.

## Next Optimization Target
The next meaningful improvement requires **computed goto** (GCC's `labels as values` extension), which replaces the switch with a direct-threaded dispatch loop. This eliminates the indirect branch misprediction penalty.

Expected improvement: **12-15%** (Nemotron-120B estimate based on Cortex-A76/A78 architecture).

## Recommendation
Keep `-O2` as the default. It is the most portable and already saturates the current dispatch architecture. Reserve `-O3` or computed goto for a future `flux-runtime-c-optimized` build target.
