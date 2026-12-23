# Computer Organisation, CPU Architecture and Assembly Fundamentals

## CPU and memory hierarchy

A CPU executes instructions using registers, arithmetic/logic units, control logic, caches and memory interfaces. A common memory hierarchy is registers, L1/L2/L3 cache, RAM and storage, with increasing capacity and latency. Cache lines and locality affect performance. Shared caches and speculative execution can create side-channel risks.

## Instruction execution

A simplified model fetches an instruction, decodes it, executes it and updates architectural state. Modern processors pipeline and execute out of order while preserving architectural behaviour through retirement. Branch prediction improves performance but has security implications when speculative effects are observable.

## Registers and flags

Registers hold operands, addresses and execution state. On x86-64, general-purpose registers include RAX, RBX, RCX, RDX, RSI, RDI, RBP, RSP and R8-R15; instruction pointer is RIP. Names and calling convention roles vary by ABI. Flags reflect results such as zero, carry and overflow.

## Endianness and data representation

Little-endian stores least-significant byte at the lowest address; big-endian stores most-significant byte first. Network byte order is big-endian. Structures and padding differ across compilers/ABIs. Never assume a host-native structure is a portable network or file format.

## Stack and calling conventions

A calling convention defines where arguments go, how return values are returned, who saves registers and stack alignment. x86-64 System V and Windows x64 differ. Stack frames commonly hold return addresses, saved registers and locals. Compiler optimisations can omit frame pointers or inline functions.

## Assembly

Assembly is a human-readable representation of machine instructions. Learn register moves, loads/stores, arithmetic, bitwise operations, comparisons, conditional branches, calls, returns, stack operations and addressing modes. Understand instruction width and sign extension. Disassembly is not the original source and names/types may be missing.

## Debugging and reverse engineering

Use GDB/LLDB, Ghidra or another trusted disassembler to inspect symbols, functions, cross-references, strings, imports, control flow, memory and registers. Start with a binary you compiled yourself. Compare source, disassembly and runtime behaviour. Avoid executing unknown samples outside a disposable, isolated analysis environment.

## Executable formats

- ELF (Linux/Unix): headers, program headers, sections, dynamic linking, symbols, relocations, PLT/GOT and interpreter.
- PE/COFF (Windows): DOS stub, PE signature, COFF header, optional header, sections, imports/exports, resources and relocations.
- Mach-O (Apple): headers, load commands, segments, sections, symbols and code signing metadata.

Learn loaders, dynamic libraries, relocations and symbol resolution. A section is a file/analysis concept; a segment describes mappings used by a loader.

## Security features

ASLR, PIE, NX/DEP, stack canaries, RELRO, control-flow integrity, shadow stacks, code signing, sandboxing and memory-safe languages reduce attack surface or exploitability. Understand how to inspect a build's mitigations and the limitations of each.

## Hardware security side channels

Timing, cache, power, electromagnetic and fault-injection side channels can reveal secrets or alter computation. Threats depend on attacker access, hardware and implementation. Use constant-time cryptographic implementations, hardware vendor mitigations, isolation and key-handling discipline.
