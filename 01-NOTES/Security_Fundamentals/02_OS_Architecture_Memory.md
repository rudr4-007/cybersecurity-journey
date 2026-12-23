# Operating Systems, Computer Architecture and Memory

## 1. Hardware and execution

The CPU executes machine instructions. Registers hold small, fast values; the ALU performs arithmetic/logic; the control unit coordinates execution. RAM holds active program/data; storage persists data. The OS kernel manages resources and provides system calls through which user-space programs request services.

## 2. Process and thread

A process is an executing program with its own virtual address space and resources. Threads within a process share much of the address space but have separate execution state such as stack/register context. Context switching lets the OS schedule work across CPU cores.

## 3. Virtual memory

Each process sees a virtual address space. OS and hardware translate virtual addresses to physical pages using page tables and the memory management unit. Benefits include isolation, protection and flexible memory management.

## 4. Stack and heap

- Stack: commonly stores function call frames, local variables and return information; managed as calls/returns occur.
- Heap: dynamically allocated memory with lifetime managed by the program/runtime.
- Data/code segments: global/static data and executable instructions.

Exact layout depends on architecture, compiler, runtime and OS. Buffer overflows, use-after-free, double free and out-of-bounds access can arise from memory-safety bugs.

## 5. System calls and privilege

Applications request privileged kernel services through system calls: file I/O, process creation, memory mapping, networking and more. User/kernel privilege separation prevents ordinary applications from directly controlling all hardware or kernel memory.

## 6. Security mitigations

- ASLR: randomises locations of key memory regions.
- DEP/NX: marks memory non-executable where possible.
- Stack canaries: detect some stack corruption.
- PIE: permits executable code relocation.
- RELRO: hardens relocation data.
- Control-flow integrity/shadow stacks: constrain certain control-flow abuse.
- Sandboxing/process isolation: limit impact.

Understand what each mitigation does and its limits; no single mitigation makes software safe.

## 7. Windows and Linux

Both have processes, threads, users, permissions, services, logs, networking stacks and system calls, but APIs, authentication, service managers, filesystems and logging differ. Learn Windows Event Logs, Registry, services, PowerShell and Active Directory alongside Linux.

## Resources

- [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)
- [Computer Systems: A Programmer's Perspective resources](https://csapp.cs.cmu.edu/)
- [Linux kernel documentation](https://docs.kernel.org/)
- [Microsoft Windows learning](https://learn.microsoft.com/en-us/windows/)
- [OpenSecurityTraining2](https://p.ost2.fyi/)
