To expand your VM ISA with the specified categories, here are the suggested opcodes with their details:

### 1. STRING Operations
- **Find**: `STRFND`
  - **Hex Range**: `0xF0`
  - **Format**: 5 bytes (opcode, string pointer, substring pointer, length)
  - **Semantics**: Search for a substring within a string and return the index.

- **Compare**: `STRCMP`
  - **Hex Range**: `0xF1`
  - **Format**: 5 bytes (opcode, string1 pointer, string2 pointer, length)
  - **Semantics**: Compare two strings and return the result (-1, 0, 1).

- **Length**: `STRLEN`
  - **Hex Range**: `0xF2`
  - **Format**: 3 bytes (opcode, string pointer, length)
  - **Semantics**: Return the length of a string.

- **Concat**: `STRCAT`
  - **Hex Range**: `0xF3`
  - **Format**: 4 bytes (opcode, dest pointer, src1 pointer, src2 pointer)
  - **Semantics**: Concatenate two strings into a destination.

### 2. INTERRUPT Handling
- **Hardware Interrupt**: `HWINT`
  - **Hex Range**: `0xF4`
  - **Format**: 2 bytes (opcode, interrupt vector)
  - **Semantics**: Trigger a hardware interrupt.

- **Trap**: `TRAP`
  - **Hex Range**: `0xF5`
  - **Format**: 2 bytes (opcode, trap code)
  - **Semantics**: Trigger a software trap.

- **Exception**: `EXCEPT`
  - **Hex Range**: `0xF6`
  - **Format**: 3 bytes (opcode, exception code, error code)
  - **Semantics**: Handle an exception.

### 3. RANDOM/DISTRIBUTION
- **Weighted Random**: `RANDW`
  - **Hex Range**: `0xF7`
  - **Format**: 3 bytes (opcode, pointer to weights, count)
  - **Semantics**: Return a random index based on weights.

- **Gaussian Random**: `RANDG`
  - **Hex Range**: `0xF8`
  - **Format**: 3 bytes (opcode, mean, stddev)
  - **Semantics**: Return a random number from a Gaussian distribution.

- **Coin Flip**: `FLIP`
  - **Hex Range**: `0xF9`
  - **Format**: 2 bytes (opcode, probability)
  - **Semantics**: Return true or false based on probability.

### 4. TIMER/CLOCK
- **Read Cycle Count**: `CYCLE`
  - **Hex Range**: `0xFA`
  - **Format**: 2 bytes (opcode, pointer to store count)
  - **Semantics**: Read the current cycle count.

- **Set Alarm**: `ALARM`
  - **Hex Range**: `0xFB`
  - **Format**: 3 bytes (opcode, cycles, callback pointer)
  - **Semantics**: Set an alarm to trigger after a number of cycles.

### 5. CRC/CHECKSUM
- **CRC32**: `CRC32`
  - **Hex Range**: `0xFC`
  - **Format**: 4 bytes (opcode, data pointer, length, result pointer)
  - **Semantics**: Compute a CRC32 checksum.

- **Checksum**: `CHECKSUM`
  - **Hex Range**: `0xFD`
  - **Format**: 4 bytes (opcode, data pointer, length, result pointer)
  - **Semantics**: Compute a simple checksum.

### 6. SORT
- **Min/Max in Range**: `MINMAX`
  - **Hex Range**: `0xFE`
  - **Format**: 4 bytes (opcode, data pointer, length, result pointer)
  - **Semantics**: Find min/max in a range.

### 7. LOOKUP/INDEX
- **First/Last Match**: `FINDMATCH`
  - **Hex Range**: `0xFF`
  - **Format**: 5 bytes (opcode, data pointer, length, value, result pointer)
  - **Semantics**: Find first/last match of a value.

### 8. STATE/MODE
- **Switch Mode**: `SWITCHMODE`
  - **Hex Range**: `0x100`
  - **Format**: 3 bytes (opcode, mode, pointer to state)
  - **Semantics**: Switch execution modes.

### 9. ENCODE/DECODE
- **Base64 Encode**: `BASE64ENC`
  - **Hex Range**: `0x101`
  - **Format**: 4 bytes (opcode, input pointer, length, output pointer)
  - **Semantics**: Encode data to base64.

- **Base64 Decode**: `BASE64DEC`
  - **Hex Range**: `0x102`
  - **Format**: 4 bytes (opcode, input pointer, length, output pointer)
  - **Semantics**: Decode base64 data.

- **Varint Encode**: `VARINTENC`
  - **Hex Range**: `0x103`
  - **Format**: 4 bytes (opcode, value, output pointer)
  - **Semantics**: Encode an integer as varint.

- **Varint Decode**: `VARINTDEC`
  - **Hex Range**: `0x104`
  - **Format**: 3 bytes (opcode, input pointer, value pointer)
  - **Semantics**: Decode a varint.

- **UTF-8 Encode**: `UTF8ENC`
  - **Hex Range**: `0x105`
  - **Format**: 4 bytes (opcode, input pointer, length, output pointer)
  - **Semantics**: Encode data to UTF-8.

- **UTF-8 Decode**: `UTF8DEC`
  - **Hex Range**: `0x106`
  - **Format**: 4 bytes (opcode, input pointer, length, output pointer)
  - **Semantics**: Decode UTF-8 data.

### 10. ATOMIC
- **Compare-and-Swap**: `CAS`
  - **Hex Range**: `0x107`
  - **Format**: 6 bytes (opcode, memory address, expected value, new value, result pointer)
  - **Semantics**: Atomically compare and swap a value.

- **Fetch-and-Add**: `FAD`
  - **Hex Range**: `0x108`
  - **Format**: 4 bytes (opcode, memory address, value, result pointer)
  - **Semantics**: Atomically add a value and return the old value.

These opcodes should cover the missing functionalities in your VM ISA, providing a comprehensive set of operations for AI agent programs.