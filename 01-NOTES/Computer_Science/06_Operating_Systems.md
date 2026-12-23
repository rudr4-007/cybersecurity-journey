# Operating Systems: Processes, Threads, Memory, Filesystems and Security

## OS purpose and kernel architecture

An operating system abstracts hardware and manages process execution, memory, storage, devices, networking and protection. Kernels may be monolithic, microkernel or hybrid in design. User applications run with less privilege than kernel code and cross the boundary through system calls.

## Processes and threads

A process is an execution environment with a virtual address space and resources. A thread is a schedulable execution flow within a process. Threads often share heap/global memory and file descriptors while having separate stacks/register state. Context switches save/restore execution state. Process isolation limits faults and access, but shared memory, IPC, inherited handles and privileged services can create attack paths.

## Scheduling

Schedulers allocate CPU time. Concepts include preemption, priorities, time slices, fairness, multicore scheduling and real-time deadlines. Starvation, priority inversion and denial of service are possible. Security controls may limit CPU quotas and process counts.

## Virtual memory

Virtual memory maps process virtual addresses to physical pages using page tables and a memory management unit. Pages may be resident, swapped, copy-on-write or memory-mapped. Page permissions include read/write/execute. ASLR randomises locations; NX/DEP prevents execution from data pages; guard pages and canaries help detect some corruption. None eliminates memory-safety defects.

## Heap and stack

The stack supports function calls and local storage; the heap supports dynamic allocations. Stack frames commonly include return addresses, saved registers and locals according to ABI/compiler. Actual layouts differ. Heap allocators manage chunks and metadata. Use-after-free, double-free, overflow and race conditions may affect both.

## Synchronisation

Mutexes, semaphores, condition variables, read/write locks and atomics coordinate concurrent access. Race conditions occur when outcomes depend on timing. Deadlocks commonly require mutual exclusion, hold-and-wait, no preemption and circular wait. Avoid by ordering locks, reducing shared state and using timeouts.

## Filesystems

Filesystems map names to metadata and blocks. Learn inode-based metadata, directory entries, journaling, copy-on-write, quotas, permissions, ACLs, mount points, symbolic links, hard links and file descriptors. Secure deletion is complicated by journaling, SSD wear levelling, snapshots and backups; encryption-at-rest plus key destruction is often more reliable than overwrite claims.

## IPC and networking

Processes communicate through pipes, message queues, shared memory, signals, sockets and RPC. IPC endpoints need authentication/permissions. Unix domain sockets are local IPC but can be exposed through filesystem permission mistakes. Windows has named pipes, RPC, ALPC and other mechanisms.

## OS security mechanisms

User/group identities, access-control checks, capabilities, ACLs, mandatory access controls, code signing, secure boot, process isolation, namespaces, containers, sandboxing, kernel module policy, audit and logging all contribute to defence. Patch management and attack-surface reduction remain essential.

## Virtualisation and containers

A hypervisor provides virtual machines with guest OS isolation. Type 1 runs directly on hardware; Type 2 runs over a host OS. Containers share a kernel and rely on namespaces/cgroups/capabilities/security profiles. VM escape and container breakout are serious but uncommon vulnerability classes; update hypervisors, runtimes and kernels, and minimise privileges.

## Observability

Learn process trees, open handles/files, system calls, memory maps, network sockets, service state, kernel logs and audit records. On Linux, use `ps`, `lsof`, `strace`, `journalctl`, `/proc`; on Windows, use Process Explorer, Event Viewer, ETW and Sysinternals. Correlate process ID with creation time because PIDs are reused.
