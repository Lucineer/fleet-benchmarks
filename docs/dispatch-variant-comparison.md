# FLUX VM Dispatch Variant Comparison

## Variants
| Variant | File | Technique | ADD (Mops/s) | Mixed (Mops/s) |
|---------|------|-----------|-------------|----------------|
| Switch | flux_vm.c | C switch statement | 399 | 359 |
| Computed Goto | flux_vm_cg.c | GCC labels-as-values | 1,096 | 1,503 |
| Token-Threaded | flux_vm_token.c | Pre-decoded struct array | TBD | TBD |
| Subroutine-Threaded | flux_vm_subroutine.c | Function pointer dispatch | TBD | TBD |
| Coroutine-Threaded | flux_vm_coroutine.c | Budget-based yield/resume | TBD | TBD |

## Dimension Analysis
Each variant optimizes a different dimension:

| Dimension | Best Variant | Why |
|-----------|-------------|-----|
| Raw throughput | Computed goto | Eliminates switch branch misprediction |
| Memory efficiency | Switch | No extra tables or allocations |
| Repeated execution | Token-threaded | Pre-decode cost amortized over many runs |
| Debuggability | Switch | Easy to set breakpoints per case |
| Hook insertion | Subroutine | Function pointers can be wrapped |
| Cooperative multitasking | Coroutine | Budget-based yielding |
| Portability | Switch/Subroutine | No compiler extensions needed |
| Code clarity | Subroutine | Each opcode is a named function |

## What the Variant Family Teaches Us
The fleet doesn't need one VM implementation. It needs a vocabulary of execution strategies. Different agent scenarios demand different dispatch mechanisms:
- A home companion robot (real-time sensor response) needs computed goto
- A batch data processor (repeated execution) needs token-threaded
- A debugging/profiling tool needs subroutine-threaded hooks
- A multi-agent scheduler needs coroutine-threaded yielding

This is why we build all of them. Not to find the "best" one, but to understand the space.
