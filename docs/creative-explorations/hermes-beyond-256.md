Here is my analysis of the 256-opcode FLUX VM architecture you described:

1. Mechanisms for infinite computation with a finite ISA:
   - Memory indirection: Using memory addresses to access a large memory space allows programs to work with more data than what fits in registers. Pointers and indirect addressing modes enable this.
   - Looping: Jumps and branches that return the program counter to an earlier instruction allow repeating a sequence of instructions arbitrarily many times. 
   - Subroutines: Jumping to a distant part of the instruction space and later returning enables reusing code. Subroutines/functions are a key abstraction for managing complexity.
   - A2A Delegation: When the VM encounters an instruction it doesn't natively support, it could delegate execution to an external agent or accelerator. This extends the VM's capabilities.
   - Confidence Propagation: Predicting or speculatively executing likely future instructions could improve performance by prefetching data and removing control hazards.

2. What's missing to express things it currently cannot:
   - Floating-point arithmetic: For scientific and graphical workloads.
   - Vector operations: For parallel computations on arrays of data. Important for machine learning, multimedia etc. 
   - Cryptographic primitives: Accelerating common algorithms could greatly improve performance of blockchain and security applications.
   - Concurrency: Mechanisms for multithreading, synchronization, atomicity. Essential for utilizing multi-core processors.
   - I/O operations: Interacting with storage, network, peripherals and other external devices. These could be handled by traps/syscalls.

3. Self-modifying code and meta-opcodes:
   - Modifying program code at runtime is a powerful capability. It allows dynamically generating code, runtime code specialization, and even evolutionary algorithms that "evolve" their own code.
   - However, self-modifying code is difficult to reason about and prone to subtle bugs. It breaks assumptions that compilers and static analysis tools rely on.
   - It's also a security risk, as it enables code injection attacks if an attacker can modify running code.
   - Overall, I would caution against supporting self-modifying code in FLUX. Better to keep code immutable and rely on higher-level mechanisms like just-in-time compilation to specialize code.

4. Multi-word instructions and JIT compilation:
   - Recognizing common patterns of opcodes and fusing them into a single "macro-op" is a powerful optimization. It effectively creates larger, more expressive instructions.
   - This is a form of just-in-time (JIT) compilation. If the VM can translate patterns of instructions into more efficient forms at runtime, that is essentially JITting.
   - The benefits are removing interpretation overhead, reducing instruction count, and enabling further optimizations.
   - JIT compilation also allows targeting specialized hardware accelerators for parts of the program that match common patterns.
   - The downsides are increased complexity of the VM, and potentially increased memory usage if the JIT is not careful about code caching.

5. When does the VM become the bottleneck:
   - The 256 opcode limit means the VM can only support a limited number of operations natively before it has to do more work to provide required functionality.
   - 64 registers is a large number, but could still be limiting for programs with high register pressure. Spilling to memory is expensive.
   - The 64KB memory limit is quite constraining. Programs that work with large datasets will quickly run out of memory. Paging or overlays could help but have high overhead.
   - Overall, workloads that require a lot of computation on large datasets are likely to be bottlenecked on this VM. Complex real-world applications would likely struggle.
   - Extending the VM with hardware acceleration for common operations could help. So could adding support for larger address spaces, more memory, and more advanced memory management.

6. One extension to add to FLUX architecture:
   - If I could only add one extension, it would be support for modular programming and dynamic linking.
   - The ability to compile code into reusable modules or libraries, and load and link them at runtime, is crucial for building large, complex systems.
   - Dynamic linking allows extending the system after deployment, fixing bugs, and adding new functionality.
   - It also enables code sharing and reuse, as common modules can be shared between programs.
   - To support this, I would add opcodes for loading modules, resolving symbols, and transferring control between modules.
   - This would be more valuable than any single other feature, because it unlocks building vastly more complex systems on top of the VM.

In conclusion, while the 256-opcode FLUX VM is an interesting experiment in simplicity, it will quickly run into limitations when trying to support complex real-world workloads. Careful addition of key features like floating-point math, vector operations, concurrency, and dynamic linking would go a long way to making it more practically useful. But the constraints of the architecture mean it will always be a special-purpose VM rather than a general-purpose computing platform.