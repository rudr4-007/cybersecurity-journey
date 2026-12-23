# C++ Programming for Systems and Security Engineering

## C++ model

C++ adds abstraction and resource-management mechanisms to low-level systems programming. It remains possible to write unsafe code: raw pointers, manual allocation, data races, invalid iterators, integer overflow and lifetime errors remain relevant. Modern C++ emphasises RAII, value semantics, standard containers, algorithms, smart pointers and strong types.

## Core language

Study declarations, fundamental types, references, pointers, const-correctness, functions, overloads, namespaces, classes, constructors/destructors, access control, inheritance, virtual functions, templates, exceptions, lambdas, move semantics and operator overloading. Understand object lifetime and the difference between stack/local automatic objects, dynamic allocation and static storage.

## RAII and ownership

Resource Acquisition Is Initialisation ties resource lifetime to object lifetime. Constructors acquire resources; destructors release them. This applies to memory, files, locks, sockets and transactions.

- `std::unique_ptr<T>` expresses exclusive ownership.
- `std::shared_ptr<T>` expresses shared reference-counted ownership but can create cycles.
- `std::weak_ptr<T>` observes a shared object without increasing ownership.
- Prefer values and containers before raw `new`/`delete`.

```cpp
#include <memory>
#include <vector>

auto values = std::make_unique<std::vector<int>>();
values->push_back(42);
```

## Standard library

Understand strings, vectors, arrays, maps, unordered maps, sets, optional, variant, expected (depending on standard/library support), spans, filesystem, chrono, ranges, algorithms, streams, atomics, mutexes and threads. Prefer bounds-aware interfaces and validate untrusted data before indexing.

## Templates and generics

Templates provide compile-time generic programming. Learn function/class templates, type traits, concepts, template deduction and compile errors. Generic interfaces should constrain types clearly. Overly complex template machinery can harm maintainability and auditability.

## Exceptions and error handling

Use exceptions for exceptional failure, not normal control flow in every codebase. Ensure destructors are non-throwing and resources are RAII-managed. For security-sensitive code, do not catch and ignore errors or continue in a partially initialised state.

## Concurrency

C++ threads share process memory. Data races are undefined behaviour. Use mutexes, scoped locks, atomics, condition variables, futures and task abstractions deliberately. Define lock ordering and ownership. Avoid exposing references to objects that may be destroyed concurrently.

## Build and debugging

CMake is a common build-system generator. Use explicit compiler standard and warnings. Run AddressSanitizer, UndefinedBehaviorSanitizer and ThreadSanitizer where applicable. Debug with GDB/LLDB. Analyse dependencies, compiler flags and linker hardening in release builds.

## C++ security concerns

Bounds errors, lifetime bugs, iterator invalidation, unsafe casts, exception-safety gaps, format-string errors, integer conversion, data races and unsafe deserialisation are major risk classes. Prefer standard containers and algorithms, immutable data where possible, checked parsing, clear ownership, fuzzing and static analysis. Avoid assuming that a smart pointer alone makes all memory access safe.

## Learning references

[LearnCpp](https://www.learncpp.com/), [cppreference](https://en.cppreference.com/w/), [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) and compiler documentation.
