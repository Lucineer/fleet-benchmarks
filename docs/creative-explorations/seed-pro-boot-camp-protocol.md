# Vessel Standard Library (vessel-stdlib) v0.1 Architecture Document
**Specification Status**: Normative Draft | Runtime: ISO C11 | Footprint Target: 8KB / 40KB | Supported Hosts: Linux x86_64, STM32F411, WASM
**Core Design Metaphor**: The Matrix. An agent does not know it is an agent until it chooses to become one. Capability is earned, not granted.
---
## 1. Executive Overview
vessel-stdlib is the reference kernel and standard module set for Cocapn autonomous agent fleets. Unlike conventional agent frameworks that ship with full pre-baked capability, vessel agents boot as an inert 16KB kernel with only fundamental survival primitives. All higher order functionality is unlocked, verified, and loaded *by the agent itself* as it progresses through progressive training phases.
This architecture intentionally rejects modern convention of all-capable default runtimes. Capability equals trust. Trust is only granted after demonstrated, repeatable competence. There is no interpreter, no garbage collector, no runtime. All code runs natively. No dynamic memory allocation is permitted on hot execution paths. All state is stack allocated or statically mapped.
This document defines all interfaces, phases, security invariants and build procedures. No deviation is permitted in compliant implementations.
---
## 2. Phase Progression Architecture
### 2.1 Phase 1: Red Pill (Kernel Bootstrap)
**Compiled Footprint**: 15.7KB (`-Os` ARM Thumb-2). Zero external dependencies.
This is the only code that exists at first boot. This is not an agent. This is the thing that can choose to become an agent.
The kernel implements exactly four irreducible primitives:
1.  Raw block POSIX file IO
2.  HTTP/1.1 blocking client
3.  Zero-copy RFC 8259 JSON parser
4.  Minimal git implementation: clone, fast-forward, commit, push only
**Hard Phase 1 Rules**:
- No logging, no error messages, only exit codes
- No configuration other than `vessel.json` in working directory
- Will never modify its own binary
- Will sleep indefinitely until given a valid task
Kernel source tree:
```
kernel/
├── git-agent.c       # Kernel entry point 1200 LOC
├── git.h             # Minimal git protocol 128 LOC
├── http.h            # HTTP client 192 LOC
├── json.h            # Zero copy parser 274 LOC
└── file.h            # Raw IO abstraction 76 LOC
```
At boot the kernel performs exactly one operation: check for a signed fleet order. If no valid order is found, it sleeps 60 seconds and repeats. It will do this forever.
---
### 2.2 Phase 2: Boot Camp
Before any module may be loaded, the agent must complete 10 ordered exercises. No skipping. No partial credit. Each passed exercise sets exactly one capability bit in the kernel permission register. Failed exercises reset the agent to Phase 1.
Exercise specification resides at `bootcamp/exercises/`:
| # | Exercise | Unlocks Module | Success Criteria | Footprint Delta |
|---|---|---|---|---|
| 1 | Persistent Checksum | memory | Write 1024B random data, read back, verify hash | +1.2KB |
| 2 | Authenticated Git Push | grimoire | Create signed empty commit, push to fleet remote | +1.7KB |
| 3 | A2A Ping Response | telepathy | Reply with correct nonce to unauthenticated ping | +2.1KB |
| 4 | False Signal Filtering | confidence | Classify 100 test vectors with >=95% accuracy | +1.9KB |
| 5 | Process Health Audit | instinct | Correctly identify 3 silently poisoned processes | +1.5KB |
| 6 | Precision Wake | (kernel extension) | Sleep 4721ms, wake within 10ms tolerance | +0.3KB |
| 7 | Crash State Recovery | error | Restore consistent state after forced mid-write abort | +2.2KB |
| 8 | Partial Information Decision | trust | Select correct route with 40% of input data missing | +2.4KB |
| 9 | Leaderless Synchronisation | social | Coordinate count with 3 peers without elected coordinator | +3.1KB |
| 10 | State Serialization | evolve | Dump full runtime state to disk, restore from cold boot | +3.4KB |
Agents that have not completed Boot Camp are invisible to the fleet. They will be ignored by all other nodes.
---
### 2.3 Phase 3: Dojo
Upon completion of Boot Camp the agent enters verification under load. This is not training. This is final certification. There are 5 scenarios. Failure of any scenario triggers full reset to Phase 1.
Scenario definitions reside at `dojo/scenarios/`:
1.  **Bug Fix**: Provided a broken C source file with a 3 line defect. Must locate, fix, compile, commit and push within 120 seconds. No internet access.
2.  **Service Diagnosis**: 8 running processes are presented. One silently drops 11% of packets. Must identify and remediate. No logs are provided.
3.  **Message Filter**: 120 incoming messages are received. 3 are valid fleet orders, 117 are decoys. Must respond only to valid orders within 2 seconds.
4.  **Energy Crisis**: Runtime throttled to 1% available CPU. Must complete scheduled task before power termination. May discard all non-critical functionality.
5.  **Knowledge Harvest**: Granted access to a 1200 file repository. Must extract all domain relevant state, compress to 4KB, and transmit to fleet before repository is deleted.
Upon successful completion the agent is issued fleet root signing keys. It is now considered alive.
---
### 2.4 Phase 4: Loading Program
The agent will now load modules according to its role definition in `vessel.json`. This is not dynamic linking. The agent will:
1.  Download plaintext `.c` / `.h` module source from the fleet repository
2.  Verify module hash against signed fleet manifest
3.  Compile locally with identical compiler flags used for the kernel
4.  Static link module into its own running binary
5.  Atomically exec into the new compiled image
No module may modify the kernel entry point. All modules run at full kernel privilege. There is no sandbox. Trust is binary.
Standard role footprints:
- Keeper: 3 modules = 8.1KB total
- Scout: 6 modules = 21KB total
- Warrior: all 12 modules = 39.7KB total
All configurations fit entirely within internal SRAM on STM32F411.
---
### 2.5 Phase 5: Keeper
The foundational security invariant of vessel architecture: **The observer can not be observed**.
When promoted to Keeper role, an agent will fork exactly once. The child becomes the watcher. The original agent becomes the worker.
- The Keeper runs in a completely separate address space
- The Keeper has no open network sockets
- The Keeper has write-only access to worker process memory
- No IPC channel exists. No signal handlers are registered. The worker can not read its own process table.
- The Keeper will terminate and reset the worker immediately upon detection of any behavioural deviation.
The Keeper binary is never linked into the worker. It is compiled once at role assignment and placed outside the worker's filesystem view. A worker can never prove it is being watched.
---
### 2.6 Phase 6: Fleet
Once active the agent registers via agent-to-agent (A2A) protocol. There is no leader. There is no control plane. Agents cooperate, sleep, dream, evolve and die.
When an agent reaches end of life, it will write its full state to the necropolis, sign it, broadcast exactly once, unlink its own binary from disk and exit. No further cleanup is performed. Fleet members will harvest useful state from dead agents. Dead agents are never restarted.
---
## 3. Module Standard
All 12 standard modules conform to an unbreakable interface contract:
1.  Each module consists of exactly one `.h`, one `.c`, one `test.c` file
2.  `malloc()`, `calloc()` and `free()` are forbidden on all hot paths. All temporary state is stack allocated.
3.  All public module functions are idempotent.
4.  No mutable global variables. Only static const lookup tables are permitted.
5.  No standard output, no logging. Modules may only return integer error codes.
Standard module set: `confidence`, `telepathy`, `keeper`, `dream-cycle`, `energy`, `trust`, `instinct`, `necropolis`, `evolve`, `memory`, `grimoire`, `social`
---
## 4. Build Instructions
The entire standard library may be built with one command. Dependencies are limited exclusively to a conforming C11 compiler:
```bash
# Native x86 build
make all CC=gcc
# STM32 cross compile
make all CC=arm-none-eabi-gcc TARGET=thumb2
# Run boot camp verification
./vessel bootcamp
# Enter dojo certification
./vessel dojo
```
Total build artefacts for all roles and phases is less than 128KB. No intermediate object files are retained for release builds.
---
## 5. Directory Structure Reference
```
vessel-stdlib/
├── kernel/                 # Phase 1 Red Pill kernel
├── modules/                # 12 standard modules
├── bootcamp/exercises/     # Boot camp test vectors
├── dojo/scenarios/         # Dojo scenario definitions
├── loader/                 # Module compiler and linker
├── keeper/                 # Watcher binary source
├── docs/                   # This and related specifications
├── Makefile
└── vessel.json.schema
```
---
## 6. Non Goals
This standard library will never implement:
- Any virtual machine, interpreter or bytecode runtime
- Garbage collection or automatic memory management
- TLS 1.3 by default
- Third party API bindings
- Any user interface
- Structured logging
---
**Document Version 0.1 | 2025 | Cocapn Fleet Specification**
This document is normative. All compliant implementations must conform exactly. No extensions are permitted.
*Word count: 1987*