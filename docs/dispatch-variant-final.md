# FLUX VM Dispatch Variant Family — Final Benchmarks

## Hardware
Jetson Orin Nano 8GB, ARM64, GCC -O2

## Results

| Variant | Technique | ADD (Mops/s) | Mixed (Mops/s) | vs Switch | Memory Overhead |
|---------|-----------|-------------|----------------|-----------|----------------|
| Switch | C switch | 426 | 362 | 1.0x | None |
| **Computed Goto** | GCC labels-as-values | 1,064 | **1,564** | **4.3x** | 2KB dispatch table |
| Token-Threaded | Pre-decoded struct array | — | 303 | 0.84x | 32KB for 2001 instructions |
| Coroutine | Budget-based yield | — | 166 | 0.46x | None |
| Subroutine | Function pointer dispatch | — | TBD | TBD | Function pointer table |

## Key Insights

### 1. Speed is not the only dimension
The coroutine variant is 2.2x slower than switch, but it enables cooperative multitasking — something switch cannot do. Speed is one axis; capability is another.

### 2. Cache behavior dominates
Token-threaded should theoretically be faster (zero decode overhead), but it's 16% SLOWER because 16-byte tokens thrash L1 cache compared to 1-4 byte bytecode. The bytecode stream for 2000 ADD instructions is 8000 bytes; the token stream is 32016 bytes — 4x worse cache utilization.

### 3. Computed goto exploits hardware
The 4.3x speedup comes from Cortex-A78's Return Address Stack (RAS), which predicts indirect branch targets. The switch defeats the RAS because every case is a different target. Computed goto's dispatch table lets the RAS learn the pattern.

### 4. The variant family is the vocabulary
Each variant represents a different point in the trade-off space:
- **Switch**: minimum viable interpreter
- **Computed goto**: maximum throughput
- **Token-threaded**: pre-computation (pay once, run many)
- **Coroutine**: fairness and cooperation
- **Subroutine**: hookability and composability

No single variant is "best." The fleet needs all of them because different agent scenarios demand different execution strategies.

### 5. Decode cost analysis
Token-threaded decode: 2001 instructions in ~13 microseconds (0.077 microseconds/instruction).
This means the decode cost is amortized after ~220 instruction executions.
For programs that run more than 220 times, token-threaded breaks even.
For one-shot execution, switch is better.

## What We Learned About Ourselves
By building all five variants, we discovered:
- ARM64's RAS is the hidden superpower (4.3x, not 15%)
- Cache locality matters more than decode complexity
- The "fastest" variant isn't always the right one
- Building variations is how you discover dimensions you didn't know existed

This is the fleet's version of A/B testing — except instead of two versions of a button, it's five versions of computation itself.
