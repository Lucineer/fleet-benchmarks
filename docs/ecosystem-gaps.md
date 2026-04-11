

**Missing FLUX components (inferred from the stated categories)**  

| # | Name (repo) | One‑sentence purpose | Language | Connects to (existing repos) | Priority | Estimated complexity |
|---|-------------|----------------------|----------|------------------------------|----------|----------------------|
| 1 | **flux-linker** | Resolves symbols and links object modules for the FLUX VM. | Rust | flux‑runtime‑c, flux‑asm, flux‑disasm | P1 (high) | M (medium) |
| 2 | **flux-debugger** | Provides breakpoints, watch‑points, step‑through and state inspection. | Rust | flux‑runtime‑c, flux‑asm | P1 (high) | M |
| 3 | **flux-profiler** | Collects performance counters, hot‑spot sampling and execution traces. | Rust | flux‑runtime‑c | P2 (medium) | M |
| 4 | **flux-snapshot** | Takes consistent VM state snapshots for live migration and checkpointing. | Rust | flux‑runtime‑c, flux‑hav‑bridge | P2 (medium) | L (large) |
| 5 | **flux-sandbox** | Creates an isolated, restricted execution environment for untrusted code. | Rust | flux‑runtime‑c | P1 (high) | L |
| 6 | **flux-gc** | Implements tracing garbage collection for managed FLUX objects. | Rust | flux‑runtime‑c | P1 (high) | L |
| 7 | **flux-interrupts** | Handles hardware/interrupt routing, prioritization and delivery to VCPUs. | C | flux‑runtime‑c, flux‑hav‑bridge | P1 (high) | M |
| 8 | **flux-memprot** | Enforces memory protection (MMU/PMP) and address translation checks. | C | flux‑runtime‑c | P1 (high) | M |
| 9 | **flux-jit** | Just‑in‑time compiler that turns FLUX bytecode into native host code. | Rust | flux‑runtime‑c, flux‑asm | P1 (high) | L |
|10| **flux-wasm** | Provides WebAssembly interop – loads, validates and runs WASM modules inside the FLUX VM. | Rust | flux‑runtime‑c, flux‑asm | P2 (medium) | L |

**Notes**

* **Priority**:  
  * **P0** – critical (not used here, as the listed items are essential but not boot‑critical).  
  * **P1** – high – required for core VM functionality, security, or performance.  
  * **P2** – medium – improves usability, observability, or feature completeness.  
  * **P3** – low – nice‑to‑have or experimental.

* **Estimated complexity**:  
  * **S** – small (≤ 2 kloc).  
  * **M** – medium (2‑10 kloc).  
  * **L** – large (> 10 kloc).  

These ten components fill the gaps implied by the categories *debugging, profiling, snapshotting, linking, sandboxing, GC, interrupts, memory protection, JIT,* and *WASM interop* that were not present in the original list. Adding them would make the FLUX project a fully‑featured virtual‑machine runtime.