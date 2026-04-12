# FLUX VM Debugging Guide

Debugging FLUX VM programs can be challenging due to the unique nature of its architecture and the intricacies of its bytecode. This guide provides practical advice and tools to help developers troubleshoot and resolve common issues that arise during FLUX VM program development.

## Common Bugs and Solutions

### Bug 1: Jump Offset Calculation

**Symptom**: JMP instructions lead to incorrect addresses, causing infinite loops or out-of-bounds errors.

**Cause**: The jump offset is calculated relative to the program counter (PC) after the instruction, not from the instruction itself.

**Example**: To jump from address `0x10` (4 bytes) to `0x20`, the correct offset is `0x20 - (0x10 + 4) = 0x0C`, not `0x10`.

**Fix**: Always subtract the size of the instruction from the target address when calculating jump offsets.

### Bug 2: LOOP Decrement

**Symptom**: The loop iterates one more or one less time than expected.

**Cause**: The LOOP opcode automatically decrements the register. Emitting a DEC before LOOP results in one fewer iteration.

**Example**: To loop 10 times with `R0 = 10`:

- **Wrong**: `DEC R0; LOOP R0, start` (loops 9 times)
- **Right**: `LOOP R0, start` (loops 10 times)

**Fix**: Avoid using DEC before LOOP unless intentional.

### Bug 3: Format F/G Little-Endian

**Symptom**: Immediate values are incorrect on ARM64 architectures.

**Cause**: Immediate values (imm16) are stored in little-endian format: `{opcode, rd, lo, hi}`.

**Example**: To represent address `100` (`0x0064`):

- **Wrong**: `{0xED, 0x01, 0x00, 0x64}` (reads as `25600`)
- **Right**: `{0xED, 0x01, 0x64, 0x00}` (reads as `100`)

**Fix**: Ensure immediate values are correctly ordered in little-endian format.

### Bug 4: Confidence as Default

**Symptom**: The agent reports `0.0` confidence for all outputs, or performance degrades.

**Cause**: Confidence values propagate through dead code paths, creating invalid values.

**Fix**: Use `STRIP_CONF` to disable confidence tracking when it's not needed.

### Bug 5: Register Pressure

**Symptom**: Values are unexpectedly overwritten.

**Cause**: FLUX VM has only 64 registers (`R0-R63`), and opcodes use them implicitly.

**Fix**: Use `PUSH/POP` to save and restore registers before and after subroutine calls.

### Bug 6: Stack Underflow

**Symptom**: POP operations return garbage values or cause random crashes.

**Cause**: Attempting to POP from an empty stack.

**Fix**: Use the `DEPTH` opcode to check the stack size before performing a POP.

### Bug 7: Energy Exhaustion

**Symptom**: The agent stops mid-task and produces no output.

**Cause**: The `ENERGY_BURN` operation consumes all available ATP before task completion.

**Fix**: Check `ENERGY_READ` before starting expensive operations and request more energy if necessary.

### Bug 8: Trust Revocation Cascade

**Symptom**: The agent suddenly cannot communicate with any vessels.

**Cause**: A single vessel's trust revocation triggers a cascade effect through the trust network.

**Fix**: Use `TRUST_READ` to verify trust scores before sending A2A messages and have fallback mechanisms for lower-trust vessels.

## Debugging Tools

- **cuda-flux-debugger**: Offers breakpoints, tracing, profiling, and replay capabilities to help identify and resolve issues.
- **flux-disasm**: Disassembles bytecode into a human-readable format, making it easier to verify and understand the program.
- **flux-asm**: Assembles text into bytecode and verifies roundtrip accuracy, ensuring the assembly process is error-free.

## Debugging Checklist

1. **Disassemble**: Use `flux-disasm` to ensure instructions match your intended logic.
2. **Verify Jump Targets**: Check all jump targets using the symbol table in `flux-disasm`.
3. **Single-Step Execution**: Run the program in single-step mode using `cuda-flux-debugger` to observe behavior at each instruction.
4. **Trace Register State**: Print the state of registers after each instruction to track changes and identify anomalies.
5. **Energy Budget**: Monitor energy levels before and after tasks to ensure sufficient resources.
6. **Confidence Values**: Verify that confidence values are logical and not uniformly `0.0` or `1.0`.
7. **Trust Scores**: Check the trust scores of communication partners to prevent trust-related issues.
8. **Test Edge Cases**: Test with empty inputs, maximum values, and zero values to ensure robustness.

By following this guide and utilizing the provided tools, developers can effectively debug and optimize their FLUX VM programs, ensuring reliable and efficient execution.