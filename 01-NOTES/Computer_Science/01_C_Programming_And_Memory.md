# C Programming, Memory Layout and Secure Systems Code

## Compilation model

C source is preprocessed, compiled to assembly/object code, assembled and linked. A compiler translates source into machine instructions; the linker resolves symbols and libraries. The executable format and ABI determine how a program is loaded and how functions communicate with the OS and libraries.

```bash
cc --version
cc -std=c17 -Wall -Wextra -Wpedantic -Wconversion -Wshadow -g main.c -o main
./main
```

Enable warnings early. During testing, compiler sanitizers can expose defects:

```bash
cc -g -O1 -fsanitize=address,undefined -fno-omit-frame-pointer main.c -o main
```

Sanitizers help find some bugs; they do not prove a program is safe. They should be used in controlled test builds, not assumed to be a production security boundary.

## Types, storage and expressions

C has integer, floating, character, pointer, array, structure, union, enum and function types. Integer width and signedness matter. Signed overflow is undefined behaviour; unsigned arithmetic wraps modulo 2^N. Integer conversions can truncate or change interpretation. Use fixed-width integer types (`uint32_t`, `int64_t`) when exact width matters and check conversion boundaries.

Understand storage duration: automatic (commonly stack-allocated), static, thread and allocated storage. The language does not require every automatic object to be physically placed on a hardware stack; stack is an implementation model.

## Pointers and arrays

A pointer stores an address. Dereferencing requires a valid pointer to an object of the expected type and lifetime. An array expression often converts to a pointer to its first element, but arrays and pointers are not interchangeable. Pointer arithmetic is only defined within an array object (or one past its end). Out-of-bounds access and use-after-free are undefined behaviour.

```c
#include <stdio.h>
#include <stddef.h>

int sum_array(const int *values, size_t count) {
    int sum = 0;
    for (size_t i = 0; i < count; ++i) {
        sum += values[i]; /* caller must provide a valid array and safe values */
    }
    return sum;
}
```

## Stack, heap, data and text

A process virtual address space commonly contains executable code/text, read-only data, initialised/uninitialised global data, heap, memory-mapped regions and one or more stacks. Actual layouts vary with OS, loader, compiler, ASLR and architecture. The stack commonly contains call frames, local variables and return state; the heap contains dynamically allocated objects. Neither term guarantees a particular address order.

## Dynamic memory

`malloc` allocates uninitialised storage, `calloc` allocates zero-initialised storage, `realloc` changes allocation size and `free` releases it. Every allocation needs one clear ownership/lifetime model. Common defects: leak, double free, use-after-free, out-of-bounds read/write, integer overflow in size calculation and uninitialised read.

```c
#include <stdint.h>
#include <stdlib.h>
#include <stdint.h>

int *allocate_ints(size_t count) {
    if (count > SIZE_MAX / sizeof(int)) return NULL;
    return calloc(count, sizeof(int));
}
```

Check allocation failures. Set released pointers to NULL when useful, but remember that this does not fix aliases to the same allocation.

## Strings and buffers

C strings are null-terminated byte sequences. Their destination capacity must be tracked separately. `strcpy`, `strcat`, `sprintf`, `gets` and similar unsafe patterns can overflow buffers. Prefer length-aware APIs and check all return values. `snprintf` prevents writing beyond the supplied size but may truncate; check its return value. `fgets` reads at most a bounded number of bytes and preserves newline if present.

## Structures and alignment

Structures contain fields with implementation-defined padding/alignment. Do not assume a packed memory layout for files or network protocols. Serialise fields explicitly with defined byte order and validated lengths. Avoid casting arbitrary byte buffers to structure pointers unless alignment, size and aliasing are handled correctly.

## Undefined behaviour and compiler optimisations

The compiler may assume undefined behaviour never occurs and optimise accordingly. Examples include signed overflow, invalid pointer dereference, out-of-bounds array access, data races and strict-aliasing violations. A bug that “works in debug” may fail under optimisation. Test multiple optimisation levels and sanitizers.

## Common memory-corruption classes

- Buffer overflow/out-of-bounds access.
- Use-after-free and double free.
- Integer overflow/truncation leading to under-allocation.
- Format-string misuse (untrusted data used as a format string).
- Uninitialised data exposure.
- Race condition and TOCTOU.

Study these as root causes and learn mitigations; reproduce defects only in intentionally vulnerable local exercises.

## Mitigations

Modern systems may use stack canaries, NX/DEP, ASLR, PIE, RELRO, fortified libc calls, control-flow integrity, shadow stacks, memory-safe language boundaries and sandboxing. They increase exploit difficulty or limit impact, but do not repair the root cause. Compiler and OS support differs.

## Debugging

Use GDB or LLDB to inspect breakpoints, registers, stack frames, variables, disassembly and crash backtraces in your own programs. Use core dumps safely; they may contain secrets. Understand calling conventions, register use, stack alignment, symbol information and optimisation effects.

## Secure C checklist

Validate lengths before copying/allocating; check overflow in size arithmetic; define ownership and lifetime; handle allocation and I/O errors; never trust null termination without verification; avoid undefined behaviour; use warnings/sanitizers/static analysis; keep dependencies current; and prefer memory-safe languages for new components unless constraints justify C.
