

**Switch dispatch (standard C switch statement)**  
- **Core trade‑off** – Gain: O(1) average‑case dispatch via a jump table; loss: extra code‑size for the table and a possible mis‑prediction penalty when the case set is sparse or not densely packed.  
- **Best choice** – When the switch has many case labels that are tightly clustered (e.g., density > 0.5) so the jump table fits in the instruction cache and branch prediction is highly accurate.  
- **What it teaches the others don’t** – Shows that a *static* control‑flow construct can be turned into a fast, data‑driven jump table without needing runtime indirection; pure switch dispatch reveals how the compiler can resolve control flow at compile time when the layout is regular.  
- **HAV term** – **“static control‑flow”** (the essence is a compile‑time‑resolved branch decision).

**Computed goto (GCC labels‑as‑values)**  
- **Core trade‑off** – Gain: the target address is materialised in a register, enabling a computed jump that can be patched or relocated without modifying the instruction stream; loss: needs an extra register and a move‑to‑register instruction, increasing register pressure and uop latency.  
- **Best choice** – When the code contains many address‑taken expressions (e.g., loop‑invariant bases, virtual‑function tables) so the register holds a useful value across many calls and the move‑to‑reg is cheap.  
- **What it teaches the others don’t** – Demonstrates that *indirect* control flow can be expressed through a register rather than a memory operand, exposing the fact that a jump target may be a value held in a register and changed by ordinary ALU ops.  
- **HAV term** – **“register‑mediated control flow”** (the essential idea is a computed jump whose destination lives in a register).

**Token‑threaded (pre‑decode bytecode into a struct array before execution)**  
- **Core trade‑off** – Gain: decoding work is moved to compile time; the CPU only needs to fetch a pre‑built token stream, giving very low per‑instruction decode latency at run‑time; loss: the token struct increases the code size (extra bytes per token) and must be emitted with the instruction stream, raising I‑cache pressure.  
- **Best choice** – When the inner loop works on a tight, repeating token pattern (e.g., a lexer that returns the same token kind many times) so the amortised decode cost per iteration is tiny and the token stream can be streamed straight to the execution core.  
- **What it teaches the others don’t** – Shows that the *fetch/decode* phases can be cleanly separated: the front end does all lexical analysis up front, producing a token array that the back end simply consumes; this decoupling is invisible in the other four variants, which blend fetch and decode into a single step.  
- **HAV term** – **“decoupled fetch‑decode”** (the core concept is that decoding can be done ahead of execution, leaving the runtime to only fetch and execute).

**Subroutine‑threaded (function‑pointer dispatch with inline handlers)**  
- **Core trade‑off** – Gain: call target is obtained via a function pointer, enabling polymorphism, virtual calls and higher‑order functions with a single indirect‑call instruction; loss: needs an extra load‑pointer instruction and an indirect‑branch, adding latency and pressure on the branch predictor and I‑cache (the pointer must be dereferenced before the call).  
- **Best choice** – When the program makes many virtual or callback calls (e.g., event‑driven frameworks, signal slots) so the amortised cost of the pointer load is tiny and the indirect call is predicted well.  
- **What it teaches the others don’t** – Illustrates that *indirection* can be represented as a data‑structure (a function pointer) rather than a computed jump or a static jump table, showing that a call target may be looked up in a table at run‑time.  
- **HAV term** – **“indirect function pointer”** (the essential idea is a call whose destination is found via a pointer stored in memory).

**Coroutine‑threaded (budget‑based execution with yield / resume)**  
- **Core trade‑off** – Gain: execution is driven by a budget (yield points) that enables cooperative multitasking, lazy generators and async pipelines with minimal per‑step overhead; loss: needs a runtime scheduler, a yield‑point mechanism and a resuming context, adding scheduling latency and extra bookkeeping for each suspend/resume.  
- **Best choice** – When the workload consists of many short‑lived, independent tasks (e.g., streaming data, async I/O) so the budgeting amortises over many yields and the scheduler cost per task is low.  
- **What it teaches the others don’t** – Shows that *control flow* can be expressed as a *budget* of yield/resume points rather than as a jump, register, or pointer, exposing a model where execution rights are granted and returned by a scheduler.  
- **HAV term** – **“budgeted yield/resume”** (the core concept is that a thread’s execution is governed by a credit‑based yield that may be suspended and resumed).

---

### Synthesis: What the Five Variants Together Reveal  

All five mechanisms describe how a virtual machine can transfer control from one point to another, but each emphasises a different dimension of the trade‑off:

| Variant | What it adds that the others miss |
|---------|-----------------------------------|
| Switch dispatch | Shows a **purely static, compile‑time jump table** can achieve O(1) dispatch when the layout is regular. |
| Computed goto | Shows that an **indirect jump** can be kept in a **register**, letting the target move without changing the instruction stream. |
| Token‑threaded | Shows that the **fetch and decode stages can be decoupled**, moving decode work to compile time and leaving the runtime to only fetch. |
| Subroutine‑threaded | Shows that **indirection** can be mediated by a **function‑pointer** data structure, making the call target a look‑up rather than a computed value. |
| Coroutine‑threaded | Shows that **execution rights** can be managed by a **budget of yield/resume points**, i.e., a credit‑based scheduling model rather than a pure control‑flow transfer. |

Together they make clear that **VM interpretation is not a single monolithic mechanism**; it is a **space of trade‑offs** between:

* **Static vs. dynamic dispatch** (jump tables vs. computed/pointer‑based jumps)  
* **Compile‑time vs. runtime work** (pre‑decoded tokens vs. yield‑based scheduling)  
* **Indirection mechanisms** (register‑held target, function‑pointer lookup, or yield‑granted resumption)  

No single variant captures the whole picture; you need to consider **all three axes** to understand how a given VM implements control flow. The synthesis tells us that the *essence* of VM dispatch is the **interplay of static/dynamic, compile‑time/runtime, and indirection**—each variant highlights one corner of this three‑dimensional trade‑off space, and only by viewing them together do we see the full nature of interpretation.