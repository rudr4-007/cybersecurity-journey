# C Programming, Computer Architecture and Memory Safety

## 1. Why C is important in security

C exposes pointers, memory layout and resource management more directly than many higher-level languages. It is useful for understanding operating systems, network software, debugging, reverse engineering and classes of memory-safety bugs. Learn to write safe C before studying vulnerability research.

## 2. Core C topics

Study in this order:

1. Source files, compiler, linker and executable.
2. Types, variables, constants and integer ranges.
3. Operators, expressions and type conversions.
4. `if`, `switch`, loops and functions.
5. Arrays and strings (including the terminating `\0`).
6. Pointers and pointer arithmetic.
7. Structures, enums, unions and `typedef`.
8. Stack storage vs dynamically allocated heap memory.
9. `malloc`, `calloc`, `realloc` and `free`.
10. File I/O and error handling.
11. Header files, separate compilation and libraries.
12. Debugging, compiler warnings and sanitizers.

## 3. Compile with warnings

With GCC or Clang, use strong warnings while learning:

```bash
gcc -std=c17 -Wall -Wextra -Wpedantic -Wconversion -g program.c -o program
./program
```

Treat warnings as information to investigate. For a supported compiler, AddressSanitizer and UndefinedBehaviorSanitizer can help find mistakes in your own programs:

```bash
gcc -g -O1 -fsanitize=address,undefined -fno-omit-frame-pointer program.c -o program
```

Compiler and sanitizer availability varies. Sanitizers help during testing; they do not prove a program is safe.

## 4. Pointers and memory

A pointer stores an address. A pointer must refer to a valid object for the operation being performed. Common mistakes include:

- Null pointer dereference.
- Use-after-free.
- Double free.
- Out-of-bounds read/write.
- Returning the address of a local stack variable.
- Memory leaks.
- Incorrect pointer arithmetic.
- Incorrect `sizeof` use.
- Confusing array length with pointer size.

When allocating memory, check the result, calculate sizes carefully, define ownership, and release allocations exactly once. Initialise data before reading it.

## 5. Integer and string safety

Integer conversions can lose information or change signedness. Check bounds before arithmetic and allocation-size calculations. Prefer bounded and well-documented string handling; always ensure destinations have sufficient capacity and strings are terminated. Avoid unsafe assumptions about input length or encoding.

## 6. Undefined behaviour

Undefined behaviour means the C standard imposes no requirements on what happens. Examples include signed integer overflow, out-of-bounds indexing, use-after-free and certain invalid pointer operations. A program appearing to work once does not make the behaviour valid.

## 7. Memory regions and process layout

At a conceptual level, a process may use:

- Text/code mapping: machine instructions.
- Read-only data: constants and some program metadata.
- Initialised and uninitialised global data.
- Heap: dynamically allocated objects.
- Stack: function call frames and local storage.
- Memory-mapped regions: shared libraries, mapped files and other mappings.

Exact layout depends on OS, compiler, architecture, loader and mitigations. Do not assume a fixed address.

## 8. Defensive compiler and OS mitigations

Understand the purpose and limitations of:

- **Stack canaries:** detect some stack overwrite patterns before a function returns.
- **NX/DEP:** mark memory non-executable where supported.
- **ASLR:** randomise locations of memory regions.
- **PIE:** allow an executable's main image to be relocated.
- **RELRO:** harden parts of relocation-related data.
- **Control-flow protections:** restrict certain unexpected control transfers.
- **Safe APIs and bounds checks:** reduce invalid memory operations at source.

Mitigations reduce exploitability; they do not repair the underlying bug. Layered defence and memory-safe design remain important.

## 9. Debugging and analysis tools

- GCC / Clang: compile and diagnose.
- GDB / LLDB: inspect your own program while it runs.
- Valgrind: detect certain memory and resource errors on supported systems.
- AddressSanitizer / UBSan: runtime instrumentation.
- Compiler Explorer: compare generated assembly for small examples.
- Ghidra: later-stage reverse engineering of binaries you are authorised to analyse.

## 10. Beginner projects

1. A bounded string utility with explicit length checks.
2. A file checksum utility using a reputable library.
3. A binary file header inspector for a documented format.
4. A small program that parses a structured input file and reports malformed records safely.
5. Compile each project with warnings and sanitizers; include tests for empty, long and malformed input.

## Free resources

- [Beej's Guide to C Programming](https://beej.us/guide/bgc/)
- [learn-c.org](https://www.learn-c.org/)
- [Harvard CS50x](https://cs50.harvard.edu/x/)
- [cppreference: C language](https://en.cppreference.com/w/c)
- [GNU GDB manual](https://sourceware.org/gdb/documentation/)
- [Compiler Explorer](https://godbolt.org/)
- [AddressSanitizer documentation](https://clang.llvm.org/docs/AddressSanitizer.html)
- [UndefinedBehaviorSanitizer documentation](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html)
- [OpenSecurityTraining2](https://p.ost2.fyi/) — systems and low-level security courses
