```
 _____                            _    _               
|  _  |                          | |  (_)              
| | | | _ __    ___  _ __   __ _ | |_  _  _ __    __ _ 
| | | || '_ \  / _ \| '__| / _` || __|| || '_ \  / _` |
\ \_/ /| |_) ||  __/| |   | (_| || |_ | || | | || (_| |
 \___/ | .__/  \___||_|    \__,_| \__||_||_| |_| \__, |
       | |                                        __/ |
       |_|                                       |___/
 _____              _                         
/  ___|            | |                        
\ `--.  _   _  ___ | |_   ___  _ __ ___   ___ 
 `--. \| | | |/ __|| __| / _ \| '_ ` _ \ / __|
/\__/ /| |_| |\__ \| |_ |  __/| | | | | |\__ \
\____/  \__, ||___/ \__| \___||_| |_| |_||___/
         __/ |                                
        |___/
```

**Author: Kayky Moreira Praxedes**

---

# Contents

- [0. Basic Concepts](#0-basic-concepts)
- [1. Architecture](#1-architecture)
- [2. Tasks](#2-tasks)
- [3. Communication](#3-communication)
- [4. Memory](#4-memory)
- [5. Input and Output](#5-input-and-output)
- [6. Files](#6-files)
- [7. Security](#7-security)
- [Sources](#sources)

---

# 0. Basic Concepts

## What Is an Operating System:

An operating system is a layer of software that sits between the hardware and the programs. Its functions include:

- **Abstraction:** Provides common interfaces for accessing complex resources. An application can read a file, for example, without knowing the details of the device that stores it.
- **Management:** Manages how programs use the processor, including CPU time and priority, as well as memory allocation, devices, and resource protection.

## Types of Operating Systems:

- **Batch:** Processes groups of tasks with little or no user interaction during execution, such as a batch of transactions.
- **Network:** Provides access to resources on other computers, such as files and printers, while keeping the computers involved identifiable.
- **Distributed:** Coordinates resources across different computers and tries to present them transparently, as if they belonged to a single system.
- **Multiuser:** Serves multiple users, controlling access to resources and how the users share them.
- **Server:** Prioritizes handling requests, maintaining availability, and managing large volumes of resources.
- **Desktop:** Prioritizes interactivity and personal applications, usually with a graphical interface.
- **Mobile:** Manages power, connectivity, and sensors.
- **Embedded:** Serves a specific purpose within a device, often with limits on memory, processing power, and energy.
- **Real-time:** Aims to ensure that deadlines are met. In hard real-time systems, missing a deadline can compromise operation. In soft real-time systems, occasional delays may be tolerable at the cost of reduced quality.

> Modern operating systems can combine several of these configurations. In real-time systems, what matters is responding within the required deadline.

## Structure of an Operating System:

- **Kernel:** Manages hardware resources and provides abstractions and services to applications.
- **Boot:** Prepares the machine and loads the kernel into memory, with the firmware, the bootloader, and the kernel itself taking part.
- **Drivers:** Code modules that provide access to and control over physical devices such as graphics cards, network interfaces, and storage drives.
- **Utilities:** Supporting tools such as disk formatting tools, the shell (command interpreter), and the user interface.

![Structure of an Operating System](images/screenshot001.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 14.*

### Policies and Mechanisms:

A **policy** defines what to do, and a **mechanism** defines how to carry out the decision. In scheduling, for example, the policy chooses which task gets the CPU, while the mechanism saves the state of the current task and restores the state of the next one. Separating the two makes it possible to change the policy without rebuilding the entire mechanism.

### Device Addresses:

Devices have control and data registers that the processor uses to read information and send commands. The driver knows how these registers are organized and accesses them through **memory-mapped I/O** (MMIO) or through dedicated input/output (I/O) instructions and addresses, depending on the architecture.

## Transfers of Control:

The processor can transfer control to handle events. This handout groups them as follows:

- **Interrupt:** Signals an event external to the instruction being executed, such as a network packet arriving or a timer expiring.
- **Exception:** Signals an event that occurs during instruction execution, such as division by zero, an invalid instruction (an undefined opcode), or an attempt to access a memory page that is currently unavailable.
- **Trap:** Intentionally requests a transfer of control from software, such as when entering a kernel service through a controlled entry point.

> Terminology varies by architecture and reference. In some, trap is a more general term or a category of exception.

![Example of an Interrupt](images/screenshot002.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 18.*

1. While a process is running, the Ethernet card receives a packet and sends an interrupt request (IRQ) to the processor.
2. Control passes to the routine that handles the received data.
3. When the routine finishes, the original process can resume, or another task can get the CPU if the system reschedules.

## Privilege Levels:

The organization depends on the architecture, but modern operating systems typically use two conceptual levels:

- **Lower privilege:** Reserved for applications (user mode), which have limited access to protected operations and resources.
- **Higher privilege:** Reserved for the kernel (kernel mode), which can perform restricted operations and manage system resources.

## System Calls (Syscalls):

**System calls** let applications request services such as reading files, exchanging data over a network, and creating processes. Control passes through a defined entry point to privileged kernel code. The kernel checks the request, performs the service, and returns the result. This lets an application use protected resources without giving it unrestricted access.

![Example of a Syscall](images/screenshot003.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 23.*

> Entering the kernel can leave the same task running. Likewise, after handling an interrupt, the processor can return to the original task.

---

# 1. Architecture

## Kernel Organization:

### Monolithic Systems:

The main services run inside the kernel in privileged mode, including process, memory, file, and network management, as well as drivers. Direct communication improves **performance**, but dependencies increase **complexity**, and a fault can compromise the whole system.

> A monolithic kernel can consist of modules, some of which can be loaded as needed.

### Microkernel Systems:

These systems keep essential protection, execution, and communication mechanisms in the kernel, while services such as file systems and some drivers can run in separate processes. This improves **modularity and fault isolation**, but requires communication between components. The cost of that communication depends on the implementation.

### Layered Systems:

These systems divide responsibilities into layers. The lower layers deal with hardware, the middle layers manage resources and provide abstractions, and the higher layers offer services to applications. The organization makes maintenance easier, but passing through many layers can add overhead.

### Hybrid Systems:

These systems combine features of the preceding models. They can group closely related routines to preserve efficiency while maintaining interfaces and modules that make the system easier to organize and maintain.

## Virtualization:

### Virtual Machines:

A virtual machine provides an execution environment built in software, often with hardware support. An **application virtual machine**, such as the Java Virtual Machine (JVM), runs code in its own environment. A **system virtual machine** can run an entire operating system. The latter involves:

- **Host:** The machine that provides the physical hardware resources.
- **Hypervisor:** The layer that creates and manages virtual machines and controls access to the host's resources.
- **Guest:** The operating system that runs inside the virtual machine.

A **native hypervisor (type 1)** runs directly on the hardware, as Xen and VMware ESXi do. A **hosted hypervisor (type 2)** runs on top of a host operating system, as VirtualBox and VMware Workstation do.

![Native and Hosted Hypervisors](images/screenshot004.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 33.*

### Containers:

Containers isolate execution environments at the operating system level. Each container packages applications and their dependencies, but **shares the kernel** with the other environments on the same host.

- **Isolation and resources:** The system restricts which resources each environment can see and access. Communication and limits on memory and CPU use are configurable. Whether those limits apply by default depends on the configuration.
- **Advantage over virtual machines:** Each instance can start without loading a separate kernel, reducing resource use and startup time.
- **Limitation:** Containers depend on the shared kernel. A container can include files from another distribution and still use the host's kernel.

## Advanced Types of Operating Systems:

### Exokernel:

An exokernel gives applications more control over resources while keeping **protection and safe sharing** in the kernel. Application libraries can implement policies for memory, storage, and communication. This allows greater specialization and gives the libraries more responsibility for resource management.

### Unikernel:

A unikernel combines an application and the system components it needs in a specialized image. It usually uses a single address space, without the isolated processes of a traditional operating system, and can run on a hypervisor or directly on hardware.

- **Advantages:** Omitting unnecessary services and utilities can reduce memory use and the attack surface and allow fast startup.
- **Limitations:** Specialization reduces flexibility and can make debugging harder. Faults remain possible with fewer components, and the absence of internal isolation can increase the impact of a fault.

![Unikernel System](images/screenshot005.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 36.*

---

# 2. Tasks

## Programs and Tasks:

A **program** is a stored sequence of instructions. A **task** is an activity in progress with its own state. It can be interrupted and later resume where it left off.

## Ways of Running Tasks:

### Single-Tasking Systems:

A single-tasking system runs one task at a time until it finishes. If the task waits for an I/O operation, the processor may remain idle.

### Multitasking Systems:

A multitasking system keeps several tasks in progress by switching between them on the CPU. If one task blocks while waiting for I/O, another can run. In **cooperative multitasking**, the current task must yield, block, or finish. An infinite loop can prevent switching. In **preemptive multitasking**, the system can take away the CPU without the task's cooperation.

> Ordinary waits for RAM access do not trigger task switches. This example involves a blocking wait, such as waiting for I/O.

### Time Sharing:

Time sharing distributes CPU time to keep the system responsive. Each task gets a **time slice** (quantum), after which it may be preempted. Short slices let tasks take turns more often but increase the cost of context switches. Long slices reduce that cost but make other tasks wait longer. Priorities can also affect how the CPU time is distributed.

### Concurrency and Parallelism:

**Concurrency** means several tasks make progress over the same period, even if they take turns on a single CPU. **Parallelism** means tasks actually run at the same time on more than one processing unit.

> One cook taking turns between two dishes works concurrently. Two cooks preparing the dishes at the same time work in parallel. Interleaving can cause conflicts over shared resources, even on a single CPU.

## Task States:

- **Ready:** Has everything it needs to run and is only waiting for processor time.
- **Running:** Is currently using the processor.
- **Blocked:** Cannot continue while waiting for an event or resource, such as data arriving over the network, a disk read, or user input.
- **Terminated:** Has finished and no longer needs the processor.

A ready task moves to the running state when it gets the CPU. If it needs to wait for I/O, it blocks and becomes ready again when the operation finishes.

![Task State Diagram](images/screenshot006.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 45.*

## Task Management:

### Execution Context:

The execution context holds the information needed to pause a task and resume it where it left off. This includes the program counter (PC), the stack pointer (SP), and the CPU's other registers.

> Memory, open files, and connections are also part of a process's overall state. They stay in place during a context switch.

### TCB (Task Control Block):

The TCB records a task's identifier, state, priority, saved context, and references to its resources. This makes it possible to track and resume the task. A TCB is typically implemented with a data structure such as a C `struct`.

### Context Switching:

A context switch moves the CPU from one task to another:

1. Save the context of the currently running task in its TCB.
2. Choose the next task to run.
3. Restore the next task's context when it takes over the processor.

- **Dispatcher:** Performs the low-level context switch.
- **Scheduler:** Evaluates ready tasks and determines the order in which they run.

## Processes:

A process is an organized collection of resources used to run a program. It contains one or more threads of execution.

- **Components:** A process contains memory regions for code, data, and the stack, descriptors for resources such as files and sockets, and one or more tasks in execution.
- **Isolation:** Processes normally have **separate address spaces** protected by the memory management unit (MMU) and the operating system. Privilege levels primarily separate ordinary applications from the kernel.

Process creation depends on the operating system. In Unix-like systems, new processes can be created from existing ones, forming a hierarchy:

- **Duplication (`fork()`):** Creates a child process similar to its parent. The two have different identifiers and continue running independently.
- **Image replacement (the `exec` family):** Replaces the program running in a process while retaining the process identifier. A common pattern is to call `fork()` and use an `exec` function in the child to load another program.
- **Waiting for children:** The parent can wait for child processes to terminate and collect their termination status using `wait()` and `waitpid()`.

![Implementation of fork()](images/screenshot007.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 56.*

## Threads:

A thread is a flow of execution within a process. There are also kernel threads. An editor can use one thread to respond to the user while another processes data. The resources are organized as follows:

| Resource | Organization Within a Process |
| --- | --- |
| Code, global data, and dynamically allocated memory | Shared by the threads. |
| Files and other process resources | Shared by the threads. |
| Registers, execution position, and stack | Separate for each thread. |

> Each thread has its own stack, but other threads can access it. Threads share the address space and must coordinate access to avoid corrupting data.

### Thread Implementation Models:

These models describe how user threads map to threads recognized by the kernel. The number of kernel threads does not directly correspond to the number of physical cores:

- **N:1:** Several user threads share one kernel thread. Creating and switching between them can be inexpensive, but they cannot run in parallel on multiple CPUs. In the classic model, blocking the sole kernel thread prevents the other threads from making progress.

- **1:1:** Each user thread maps to one kernel thread. This allows independent scheduling and parallel execution when CPUs are available. Each thread requires operating system resources, which makes creating large numbers of them more costly.

- **N:M:** Maps several user threads to several kernel threads. This combines flexibility and parallelism but requires coordination between the two levels, adding complexity.

## Task Scheduling:

Scheduling determines the order in which ready tasks run according to the system's goals. A policy can favor different kinds of tasks. **CPU-bound** tasks spend more time processing. **I/O-bound** tasks alternate between processing and waiting for devices or data.

### Scheduling Criteria:

- **Turnaround time:** Time from a task's creation to its completion.
- **Waiting time:** Total time spent in the ready queue. Time spent blocked while waiting for I/O is excluded.
- **Response time:** Time between a request and the start of its response. In scheduling exercises, it is usually measured from the task's arrival to its first execution.
- **Fairness:** Appropriate distribution of processor time among tasks according to the system's policy, which may allocate unequal amounts of time.

### Scheduling Algorithms:

The following examples use the same task table and simplified assumptions so the algorithms can be compared:

| Task | `t1` | `t2` | `t3` | `t4` | `t5` |
| --- | --- | --- | --- | --- | --- |
| Arrival | 0 | 0 | 1 | 3 | 5 |
| Duration | 5 | 2 | 4 | 1 | 2 |
| Priority | 2 | 3 | 1 | 4 | 5 |

> For tasks with the same priority and start cycle, the **tie-breaker** is task number, with the lowest number first.

- **FCFS (First-Come, First-Served):** Runs tasks in the order they enter the ready queue, without preemption. A long task can make several short tasks wait behind it.

![FCFS Scheduling](images/screenshot008.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 73.*

- **Round Robin:** Preempts tasks based on time. When a task uses up its quantum and can still run, it returns to the end of the ready queue. If it blocks or finishes first, it releases the CPU early.

![Round Robin Scheduling](images/screenshot009.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 74.*

- **SJF (Shortest Job First):** Chooses the ready task with the shortest next CPU burst, without preemption. In exercises where each task has a single burst, the burst length is the task's total execution time.

![SJF Scheduling](images/screenshot010.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 76.*

- **SRTF (Shortest Remaining Time First):** The preemptive version of SJF. It runs the task with the least time remaining in the CPU burst and can interrupt the current task if another task with less time remaining enters the ready queue.

![SRTF Scheduling](images/screenshot011.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 77.*

> In practice, the lengths of upcoming CPU bursts are generally unknown. Policies based on those lengths need **estimates**, which can come from execution history. SJF and SRTF can also starve long tasks if short tasks keep arriving.

- **PRIOc (Cooperative Priority):** Chooses the ready task with the highest priority. Under this policy, the current task runs until it finishes, blocks, or yields the CPU. The processor can still handle device interrupts.

![PRIOc Scheduling](images/screenshot012.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 78.*

- **PRIOp (Preemptive Priority):** Works like cooperative priority scheduling but uses preemption. If a higher-priority task enters the ready queue, **the current task is paused** so the new one can run.

![PRIOp Scheduling](images/screenshot013.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 78.*

- **PRIOd (Dynamic Priority):** Changes priorities over time. **Aging** increases the priority of waiting tasks, reducing the risk of starvation. The rules for raising and restoring base priority depend on the policy, which must allow tasks that have been passed over to make progress.

![PRIOd Scheduling](images/screenshot014.png)<br>
*Source: **Adapted** from MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 80.*

**Comparison of the algorithms:**

| Scheduling Algorithm | **FCFS** | **RR** | **SJF** | **SRTF** | **PRIOc** | **PRIOp** | **PRIOd** |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Average turnaround time ($T_t$) | 8.0 | 8.4 | 5.8 | 5.4 | 6.6 | 5.6 | 5.8 |
| Average waiting time ($T_w$) | 5.2 | 5.6 | 3.0 | 2.6 | 3.8 | 2.8 | 3.0 |
| Number of context switches | 4 | 7 | 4 | 5 | 4 | 6 | 6 |
| Total processing time | 14 | 14 | 14 | 14 | 14 | 14 | 14 |

### Priority Inversion:

Priority inversion occurs when a high-priority task has to wait for a resource held by a low-priority task. If medium-priority tasks delay the low-priority task, they also indirectly delay the high-priority task, even though they do not share the resource with it.

![Priority Inversion](images/screenshot015.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 88.*

### Priority Inheritance Protocol:

The task that holds the resource can **temporarily inherit the priority** of the blocked task. Medium-priority tasks then stop preempting it until it releases the resource and loses the inherited priority:

![Priority Inheritance Protocol](images/screenshot016.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 88.*

1. The **low-priority task** starts running and acquires the exclusive resource (R).
2. The **high-priority task** requests (R) and blocks, causing the **low-priority task** to inherit its priority temporarily.
3. The **medium-priority task** cannot preempt the **low-priority task**, allowing it to finish using the resource.
4. The **low-priority task** releases (R) and loses the inherited priority. In this example, the **high-priority task** takes over the CPU and continues.

> Inheritance reduces the delay caused by medium-priority tasks. The resource still takes time to release, and deadlocks require separate handling.

---

# 3. Communication

**Communication** lets tasks exchange information. **Synchronization** coordinates the order of operations and access to resources. Threads within a process can use the memory they already share. Separate processes use mechanisms such as message channels or shared memory that the operating system allows them to access.

## Types of Communication:

### Direct and Indirect Communication:

In **direct** communication, the sender identifies the receiver. In **indirect** communication, tasks use a channel or mailbox without directly identifying the task that will produce or consume each message. Either type can use blocking operations or involve the kernel.

### Channel Characteristics:

- **Capacity:** Zero capacity provides no storage and requires the send and receive to meet. Bounded capacity uses a finite buffer. Unbounded capacity is a theoretical simplification because real resources are finite.
- **Reliability:** A channel can guarantee delivery, integrity, and ordering. The guarantees and possible failures depend on the mechanism and protocol.
- **Number of participants:** A channel can have one sender and one receiver (1:1) or multiple participants (M:N). In a work queue, one receiver consumes each message. An event channel can deliver a message to several subscribers.

### Synchrony and Blocking:

In **synchronous** communication, tasks coordinate to complete the exchange. Without storage, the send waits for a matching receive. In **asynchronous** communication, the message can remain in storage until the receiver consumes it.

Whether an operation blocks depends on what it needs. A receive may need data to be available, and a send may need room in the buffer. A **nonblocking** operation returns immediately so that the program can handle unavailability. In **semi-synchronous** communication, the wait has a deadline (timeout). When the time expires, the program must handle the failure by retrying or canceling the request.

## Communication Mechanisms:

### Pipes:

In the usual Unix model, a pipe is a one-way communication channel between processes, with a write end and a read end. It carries a **byte stream** without message boundaries. The shell and programs can both use pipes.

A pipe has a finite buffer whose size depends on the system and its configuration. In blocking mode, a read on an empty pipe waits if any write end is open. If the pipe is full, a write may wait for data to be consumed. Once all write ends are closed and the remaining data has been read, the next read indicates end of file.

An **anonymous pipe** has no name in the file system. Related processes typically share it, and it disappears once its references are closed. In `ls | grep "txt"`, the shell uses a pipe to connect the output of `ls` to the input of `grep`.

A **named pipe (FIFO)** is created with `mkfifo` and accessed by path according to its permissions. The name persists until someone removes it. The data sent through the pipe is never written to disk by the pipe.

After `mkfifo canal`, running `echo "Olá" > canal` normally waits while opening the pipe for writing. In another terminal, `cat < canal` opens the read end and receives the message, allowing the exchange to finish. The name `canal` remains available.

> Multiple readers or writers need coordination. One reader consumes each piece of data. The other readers do not automatically receive copies.

### Message Queues:

Message queues preserve **message** boundaries. Each receive removes one message, and multiple producers and consumers can use the queue. POSIX message queues deliver the highest priority first and use arrival order for messages of equal priority. Operations can block, return immediately, or wait until a deadline:

- **`mq_open`:** Creates a queue or opens an existing one. At creation, the program can set attributes such as capacity and maximum message size.
- **`mq_getattr` / `mq_setattr`:** Read queue attributes or switch between blocking and nonblocking modes. The queue's capacity and maximum message size remain fixed when using `mq_setattr`.
- **`mq_send` / `mq_receive`:** Send and receive messages. A send can wait if the queue is full, and a receive can wait if the queue is empty, unless the operations are configured to be nonblocking.
- **`mq_timedsend` / `mq_timedreceive`:** Send and receive with a deadline for waiting. The program needs to handle timeouts, and starvation can still occur.
- **`mq_close`:** Closes the descriptor the process uses to access the queue.
- **`mq_unlink`:** Removes the queue's name. The queue object is destroyed once its remaining open references are closed.

> In an order queue, several clerks enter requests, and several workers take them out one at a time.

### Shared Memory:

Shared memory gives processes direct access to the same region, reducing copies and system calls when they exchange data frequently. One process creates the region and sets its permissions. Authorized processes request a mapping and can then read and write the region. Each process can use a different address for the same data.

![Shared Memory](images/screenshot017.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 110.*

> This is like two workers using the same noticeboard. Both can read and change it, but they need to agree on who can write and when. **Sharing the memory leaves synchronization up to the tasks.**

### Sockets:

Sockets are communication endpoints for processes on the same machine or on a network. They can carry byte streams or messages, with delivery and ordering guarantees that depend on the type. A client can use a socket to send a request to a server and receive its response.

## Coordination Between Tasks:

A **critical section** is a piece of code that accesses shared resources and needs protection from conflicting accesses.

Two tasks deposit `50` and `1000` into an account with a balance of `0`. If both read the balance before either updates it, they calculate balances of `50` and `1000`. One write overwrites the other, even though the expected balance is `1050`:

**Ideal Case (Separate Operations):**

![Separate Deposits](images/screenshot018.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 110.*

**Concurrent Operations:**

![Simultaneous Deposits](images/screenshot019.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 110.*

A **race condition** occurs when the outcome depends on the order or timing of concurrent operations. Interleaving on one CPU can also cause it. An interruption between a task reading the balance and writing its update is enough.

> The conflict requires at least one write. Reading data that stays unchanged is safe from this conflict. Protection must cover the entire update, including reading, calculating, and writing.

## Requirements for a Critical-Section Solution:

- **Mutual exclusion:** Only one task at a time can run the critical section guarded by the same mechanism. Sections using independent resources can run simultaneously.
- **Progress:** If the section is free and tasks want to enter, selecting the next task must eventually happen and must be independent of tasks that do not want to enter.
- **Bounded waiting:** There must be a limit on how many times other tasks can enter after a task requests access and before it enters. This prevents starvation. The bound need not be expressed as a fixed time in seconds.
- **Independence from relative speeds:** Correctness must hold regardless of how fast one task runs relative to another. The required assumptions about execution and memory access must be known.

## Basic Solutions:

An **atomic** operation is indivisible with respect to concurrent accesses. Testing a variable and then changing it are separate actions unless a mechanism makes the pair atomic.

### Lock Variable:

A variable such as `busy` indicates whether the section is occupied. Because the test and assignment are separate, two tasks can see the section as free before either marks it as occupied, violating mutual exclusion:

```c
int busy = 0;         // the section is initially free

void enter() {
    while (busy) {}   // wait while the section is occupied
    busy = 1;         // mark the section as occupied
}

void leave() {
    busy = 0;         // release the section
}
```

### Strict Alternation:

Strict alternation sets a repeating order for entry (task 0, task 1, and so on), but it can prevent **progress**. A task may wait for another task that has no intention of entering, even when the section is free.

```c
int num_tasks = 2;
int turn = 0;                      // start with task 0

void enter(int task) {
    while (turn != task) {}        // wait for this task's turn
}

void leave(int task) {
    turn = (turn + 1) % num_tasks; // pass the turn to the next task
}
```

### Dekker's and Peterson's Algorithms:

These algorithms combine a flag indicating interest with a turn variable to break ties. Here is **Peterson's algorithm for two tasks**:

```c
int turn = 0;
int wants[2] = {0, 0};

void enter(int task) {             // task can be 0 or 1
    int other = 1 - task;
    wants[task] = 1;               // indicate that this task wants to enter
    turn = other;                  // give the other task precedence
    while (wants[other] && turn == other) {}
}

void leave(int task) {
    wants[task] = 0;               // withdraw the request for the section
}
```

If only one task wants to enter, it can proceed immediately. If both want to enter, the turn variable breaks the tie. Under the assumptions of the classic model (atomic reads and writes that follow the assumed ordering), the algorithm guarantees mutual exclusion, progress, and bounded waiting.

> In real programs, compilers and processors can reorder memory accesses. Ordinary C variables lack the required guarantees, so programs need appropriate synchronization mechanisms. Adding `volatile` does not supply those guarantees.

### Busy Waiting and Blocking:

**Busy waiting** repeatedly checks a condition and consumes CPU time. Blocking lets another task run, but both blocking and waking a task have a cost. Short waits can therefore justify locks such as spinlocks.

Atomic hardware operations help build correct locks. Busy waiting and fairness still depend on how those operations are used.

## Coordination Mechanisms:

### Mutex:

A mutex is a mutual exclusion lock. Think of a room with a single key. Whoever takes the key can enter and must return it when leaving. In the bank account example, the mutex must protect the whole sequence of reading the balance, calculating the new value, and writing it:

- **Acquisition (`lock`):** Takes ownership of the lock. If the lock is held, the operation can block the task.
- **Release (`unlock`):** Returns the lock so another task can acquire it. As a rule, the task that owns the mutex must release it.

### Semaphores:

Semaphores use a **counter** to represent available slots or events. A counting semaphore manages several units. A binary semaphore represents one available unit and can provide mutual exclusion. In the teaching model below, the semaphore also maintains a waiting queue and two atomic operations:

- **Down (Acquisition):** Decrements the counter by 1. If `counter >= 0`, the task obtains permission and continues. If `counter < 0`, the task blocks and joins the queue.
- **Up (Release or Signal):** Increments the counter by 1. If `counter <= 0`, a waiting task is unblocked with permission already reserved for it. If `counter > 0`, the permission is available for a future acquisition.

> In this model, the absolute value of a negative counter gives the number of waiting tasks. Other implementations keep the counter at zero and track blocked tasks separately.

A parking lot with two spaces starts with a counter of `2`. Two acquisitions bring it to `0`. A third brings it to `-1` and blocks the task. Freeing a space returns the counter to `0` and reserves that space for the waiting task.

> Once unblocked, the task still depends on the scheduler to run. The implementation determines which waiting task to choose and may use an order other than arrival.

### Condition Variables:

Condition variables organize waits for a condition, such as an item arriving. **The program's data represents the condition**, and a mutex protects that data. The task acquires the lock, checks the condition, and waits if it cannot proceed yet:

- **`wait` (Wait):** Atomically releases the mutex and blocks the task. It reacquires the lock before returning.
- **`signal` (Signal):** Unblocks at least one waiting task (POSIX). The choice of task and when it runs remain unspecified.
- **`broadcast` (Signal All):** Notifies all waiting tasks. Each of them still needs to acquire the mutex before proceeding.

```text
lock(mutex)

while buffer_empty:
    wait(items_available, mutex)
remove_item()

unlock(mutex)
```

The `while` loop checks the condition again. Another consumer can remove the item before the task that woke up acquires the mutex. Interfaces such as POSIX also allow spurious wakeups, so **a task must check whether it can proceed after waking**.

> A notification is lost for any task that starts waiting later. The shared state, checked while holding the mutex, determines whether the task needs to wait.

### Monitors:

Monitors group data and operations protected by **mutual exclusion** and can provide condition variables. In Java, `synchronized` instance methods use the object's monitor. Separate tasks cannot run synchronized methods on the same object at the same time, even when they call different methods.

This organization reduces manual lock management. The programmer still has to decide what to protect and how tasks should wait, and races or deadlocks can still occur elsewhere in the program.

## Practical Implementation Examples:

### Producer/Consumer (Buffer Management):

This model coordinates tasks that produce and consume data at different rates using a fixed-capacity shared buffer.

- **Producer:** Creates items and puts them in the buffer. If it is full, the producer waits for a space to become available.
- **Consumer:** Removes and processes items. If the buffer is empty, the consumer waits for a new item to be produced.

> This model appears in pipes, print queues (programs produce documents and the printer consumes them), and media streaming (the network fills the buffer and the application consumes the data for playback).

### Dining Savages (Batch Production):

This is a variation of the **producer/consumer** model with batch processing. A cook (producer) fills a fixed-capacity pot (buffer) from which several diners (consumers) take servings.

- **Producer (cook):** Prepares a batch to fill the pot. The cook then waits until the pot needs refilling.
- **Consumers (diners):** Take servings while any remain. When a consumer finds the pot empty, they request a refill and wait for the new servings.

The coordination mechanism must prevent conflicting attempts to take servings and duplicate requests to refill the pot.

> Batch production can reduce the cost per item, depending on the implementation. A consumer who finds the pot empty must wait for the whole batch to be prepared.

### Readers/Writers:

This model covers shared data structures that tasks can examine (read) or modify (write).

- **Readers:** Only examine the data. Several reads can occur simultaneously as long as no conflicting write is in progress.
- **Writers:** Modify the data. In this model, a writer needs exclusive access, so all other readers and writers must stay out of the structure until the change is complete.

Continually favoring readers can cause writer **starvation**. Favoring writers can have the opposite effect. The policy also needs to account for tasks that are already waiting.

> In a bank system based on this model, several terminals could read a balance at the same time. To update it, the writer would need exclusive access to the protected structure, preventing conflicting reads and writes until it finishes.

## Deadlocks:

A deadlock occurs when tasks get stuck waiting on one another. Each waits for a resource held by another blocked task or for an action that task must perform. Deadlocks can involve locks, devices, communication, and data in memory.

### Dining Philosophers:

Imagine five philosophers at a round table with one chopstick between each pair of plates. They alternate between **thinking** and **eating**, and each needs both adjacent chopsticks to eat. If all of them pick up the chopstick on the right (blue) before anyone gets both:

1. Each philosopher holds one chopstick and tries to get the one on the left (red).
2. The neighboring philosopher holds that chopstick and is also waiting for another one.
3. Since nobody puts down a chopstick before eating, the cycle of waiting persists.

![Dining Philosophers](images/screenshot020.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 144.*

Nobody eats or puts down a chopstick. The philosophers can get hungry at different times. A deadlock only requires that their acquisitions produce this cycle.

### Conditions for Deadlock:

In the resource allocation model, four conditions must be present for a deadlock to occur:

- **Mutual exclusion:** At least one resource involved can be used by only one task at a time.
- **Hold and wait:** A task keeps resources it already holds while waiting for others.
- **No preemption:** The resources involved cannot be forcibly taken away. Whoever holds them must release them.
- **Circular wait:** The dependencies form a cycle. For example, task 1 waits for a resource held by task 2, which waits for one held by task 3, which waits for one held by task 1.

In a resource allocation graph with **only one instance of each resource**, a waiting cycle indicates a deadlock. With **multiple instances**, other instances may let a task advance and release resources, so a cycle alone is inconclusive.

> Resource preemption and CPU preemption are separate. A task can lose the CPU and still hold its locks.

### Deadlock Prevention:

Prevention organizes resource use to **eliminate at least one necessary condition**. Making the condition less likely only reduces the risk.

- **Mutual exclusion:** Replace exclusive ownership with sharing or centralized handling where possible. A print queue accepts documents without making applications hold the printer. The printer itself remains physically exclusive, and the print service still has to avoid other deadlocks.
- **Hold and wait:** Acquire all resources together or wait while holding none, so a task cannot hold some while waiting for others. This can reserve resources that sit idle. Splitting tasks reduces simultaneous demand but can still allow hold and wait.
- **No preemption:** Reclaim resources or require a task to release them when it cannot continue, so it can retry later. This applies only if reclaiming the resource preserves consistency or allows it to be restored.
- **Circular wait:** Enforce a **global acquisition order**. Given `R1 < R2 < R3 < R4`, a task holding `R2` can request `R3` or `R4` and cannot request `R1`. The dependencies all move in the same direction, so they cannot form a cycle.

> With a timeout, a task must handle giving up and release resources where appropriate. Uncoordinated retries can cause livelock, where the tasks stay active without making useful progress.

### Deadlock Avoidance:

Avoidance allows the necessary conditions to exist and controls allocation to avoid unsafe states. It can be modeled as a **state machine**. Each state represents how resources are allocated, and transitions represent acquisitions or releases.

- **Safe state:** At least one sequence exists in which every task can get any resources it may still need, finish, and release what it holds.
- **Unsafe state:** The maximum demands under consideration leave no guaranteed completion sequence. A **deadlock is possible** even if none has occurred yet.

Before granting a request, the system simulates the allocation and checks whether the resulting state is safe. If there is no safe sequence, it postpones the request. Other safe requests can still be granted.

![Example of Deadlock Avoidance](images/screenshot021.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 156.*

The **Banker's Algorithm** only lends resources if it can meet its commitments. Using available resources, current allocations, and maximum demands, it looks for a task whose remaining needs can be met. It simulates that task finishing and releasing its resources. The algorithm repeats until all tasks can finish or it can no longer find a task that can finish.

Consider **3 units** of a resource. A holds `1` and may need up to `3` in total. B holds `1` and may need up to `2`. Giving the free unit to B lets B finish and release `2` units, which then let A finish. Giving the free unit to A can leave both needing `1` more unit, with none available. The state is unsafe even before those requests arrive.

> The main limitation is that the system must know the maximum demands in advance, which is sometimes impractical in real systems.

### Deadlock Detection and Recovery:

This approach allows a deadlock to occur and acts once it detects one. Depending on the model, it examines allocations and waits and looks for cycles or also checks resource quantities to see whether tasks can finish. Recovery can use:

- **Resource preemption:** If the resource permits it, the system can take it away from a task involved or have the task release it, breaking the dependency.
- **Rollback:** Returns a task to an earlier valid state, releasing resources it acquired after that point. This requires recoverable states, such as checkpoints.
- **Task termination:** Ends one or more tasks to break the cycle. The system must handle resources and data that are not recovered automatically.

Recovery can be expensive if it requires restoring state or discarding work. The choice depends on the resources involved and whether the tasks can restart safely.

> In **deadlock**, dependencies keep the tasks involved from progressing. In **starvation**, one task keeps getting passed over while others progress. In **livelock**, the tasks remain active, but their attempts to react produce no useful progress.

---

# 4. Memory

## What Is Memory:

When you open a text editor, the file can remain saved on the SSD while the paragraph you are editing is in **main memory (RAM)**. RAM is the computer's workspace. It holds both the instructions the processor executes and the data those instructions use. When you save the document, the program asks the operating system (OS) to write the changes to storage, where they can remain after the machine is turned off.

Think of memory as a sequence of numbered locations. On a byte-addressable machine, the number of each location is its **address**. Reading retrieves the contents of that location. Writing changes its contents. If address `100` holds the value `7`, writing `9` there changes the value to `9`. The address is still `100`.

| Layer | What It Holds | Example While Editing |
| --- | --- | --- |
| Registers | The few values the CPU works with directly. | The position of the character being examined. |
| Processor cache | Small blocks of instructions or data that may be used again soon. | The text surrounding that character. |
| RAM | Programs and data in use. | The paragraphs open in the editor. |
| Storage, such as an SSD or hard drive | Data that must persist between runs. | The saved version of the document. |

In this hierarchy, layers closer to the CPU tend to be smaller and faster. Two measures help explain the difference. **Latency** is the time spent waiting for a response to begin. **Transfer rate** is the number of bytes that can be moved per unit of time. When fetching several locations that depend on one another, each wait matters. When copying a large file sequentially, the amount of data transferred per second also matters.

![Memory Hierarchy](images/screenshot022.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 163.*

## A Process's Memory:

A process uses memory to store the instructions it runs and the data it works with. In C, three kinds of allocation help explain what happens to that data: **static**, **automatic**, and **dynamic**. The main difference is **how long the space stays reserved**.

- **Static allocation:** The space stays reserved for the entire execution of the program. This applies to global variables and local variables declared with `static`. A counter of this kind keeps its value between function calls.
- **Automatic allocation:** Each execution of a block has its own instance of ordinary local variables. Their lifetime ends when execution leaves the block. One example is a variable used only to count how many grades will be recorded during a call.
- **Dynamic allocation:** The program requests a block of memory at run time, for example with `malloc()`, and decides when to release it with `free()`. The block may remain in use after the function that requested it returns.

Consider a function that reserves space for the grades of a class:

```c
#include <stdlib.h>

int turmas = 0;  // Static

void registrar_turma(void) {
    int quantidade = 30;  // Automatic

    // The notas pointer is automatic. The block allocated by malloc is dynamic.
    int *notas = malloc(quantidade * sizeof *notas);
    if (notas == NULL) {
        return;
    }

    notas[0] = 8;
    turmas++;
    free(notas);  // Releases the block that held the grades.
}
```

If `registrar_turma()` is called twice and both allocations succeed, `turmas` goes from `0` to `1` and then to `2`. The variable `quantidade` starts at `30` on each call, and each `malloc()` reserves a block for that class's grades.

| Allocation Type | Item in the Example | Usual Location |
| --- | --- | --- |
| Static | The `turmas` counter. | In the `BSS` region because it starts at zero. Static data with other initial values is usually in `DATA`. |
| Automatic | The `quantidade` variable and the `notas` pointer. | On the stack or in registers. |
| Dynamic | The block that holds the 30 grades. | In a region managed by the allocator, such as the heap. |

The name `notas` appears in two uses that illustrate the difference. In `notas[0] = 8`, the function follows the address stored in the pointer and writes to the **dynamic block**. In `free(notas)`, it uses that address to release the block. If the function returned without releasing the block or saving its address elsewhere, the **automatic pointer** would cease to exist but the block would stay allocated. This is a **memory leak**.

## Virtual Memory and Address Translation:

A virtual address has meaning within a process's address space. It is like an apartment number. “203” identifies a unit once you know the building. Two processes can use virtual address `100` and reach different physical locations. The kernel sets up mappings and permissions. The **MMU** (memory management unit) is the processor component that applies this information on each access.

![Physical Memory Organized into Partitions](images/screenshot023.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 166.*

### Address Space:

The **virtual address space** is the set of addresses a process can represent. A machine with 32-bit virtual addresses, for example, has $2^{32}$ byte locations, or 4 GiB. A process may use only a few ranges of that space. Its RAM usage depends on which pages are present in physical memory.

![Virtual Address Space Divided Between User and Kernel Space](images/screenshot024.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 185.*

- **User space:** Holds the code and data the program can access directly. Code is in the `TEXT` region, variables with static storage duration are usually in `DATA` or `BSS`, and the allocator may use the heap to handle requests such as `malloc()`. There is also a stack for each thread and regions where the process can map libraries and files.

> The OS sets permissions by region. The code region, for example, typically allows reading and execution, while the stack needs to allow reading and writing.

![Organization of a Process's Virtual Address Space](images/screenshot025.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 187.*

- **Kernel space:** Reserved for the operating system and protected from direct access in user mode. The location and size of these ranges vary with the architecture and operating system.

### Partitions, Segments, and Pages:

In all three models, first find **where the physical region starts**, then **how many bytes to move within it**. The distance to the desired byte is the **offset**. The models differ in which unit can be placed independently in RAM.

- **Partitions:** Each resident process occupies a contiguous range of physical memory. The **base** tells where the range begins, and the **size** determines how far the process can go.

![Physical Memory Organized into Partitions](images/screenshot026.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 167.*

  **Translation:** A process occupies 500 bytes starting at physical address `4000`. To read virtual address `120`, the MMU checks that $120 < 500$ and calculates $4000 + 120 = 4120$. The last valid offset is `499`. The bounds check rejects an attempt to read location `500`.

![Address Translation with Partitions](images/screenshot027.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 168.*

- **Segments:** Each process region, such as code, data, or the stack, can occupy its own contiguous range of physical memory. The segment table records the base, size, and permissions of each region.

![Physical Memory Organized into Segments](images/screenshot028.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 169.*

  **Translation:** The address is a pair, `(segment, offset)`. To read `(2, 120)`, the MMU looks up entry `2` in the table. Suppose the entry permits reads and specifies a base of `7000` and a size of 300 bytes. Since $120 < 300$, the physical address is $7000 + 120 = 7120$. The same offset in another segment would use the base specified by another entry.

![Address Translation with Segmentation](images/screenshot029.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 170.*

- **Pages:** The virtual address space is divided into **pages**, and physical memory is divided into **frames** of the same size. The page table indicates which frame holds each page that is present in RAM. Adjacent pages of a process can occupy frames far apart.

![Physical Memory Organized into Pages and Frames](images/screenshot030.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 172.*

  **Translation:** With pages of 4096 bytes (4 KiB), where does virtual address `8202` map?

  1. Divide the address by the page size. Since $8202 = 2 \times 4096 + 10$, the page is `2` and the offset is `10`.
  2. Look up entry `2` in the process's page table. Suppose it allows reads and indicates frame `5` in RAM.
  3. Calculate the base of the frame and advance ten bytes: $5 \times 4096 + 10 = 20490$.

![Address Translation with Paging](images/screenshot031.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 173.*

The page table entry helps determine whether the page is present and whether the operation is permitted. The system can also record whether the page has been **referenced** (accessed) or **modified** (written to). These two flags help the OS choose a page to remove from RAM.

> Segmentation and paging can also work in sequence. In that case, segmentation produces a linear address that becomes the input to paging.

### Multilevel Page Tables and the TLB:

In a **linear page table**, the page number directly indicates which entry to look up. With 32-bit virtual addresses and 4 KiB pages, there are $2^{20}$ possible pages. Notice in the figure that the table reserves an entry for each one, including in ranges that the process leaves empty. At 4 bytes per entry, the complete table occupies **4 MiB**.

![Linear Page Table with One Entry per Virtual Page](images/screenshot032.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 174.*

In a **multilevel page table**, pages are grouped into ranges. In the figure below, each entry in the first table, called the **root**, represents an entire range. When a process uses a page from a range, the entry points to a **second-level table**. For an empty range, the root entry can be left without a pointer to a second-level table. This is what saves memory.

![Root and Second-Level Tables in Multilevel Paging](images/screenshot033.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 175.*

To compare the two figures, suppose each table in the two-level model has 1024 entries of 4 bytes each. A second-level table **occupies 4 KiB of memory** and can map 1024 pages of 4 KiB each, so it **covers 4 MiB of virtual addresses**. If the process uses pages from only two ranges, it needs the root and two second-level tables, for $3 \times 4\,\text{KiB} = 12\,\text{KiB}$ of page tables. In the linear organization, the complete table would occupy the same 4 MiB regardless of the ranges used.

**Two-level translation.** Let's translate `0x01803E9A`. The `0x` prefix indicates hexadecimal notation, in which each digit represents four bits. Since $1024 = 2^{10}$, **10 bits select the entry** at each level. Since $4096 = 2^{12}$, the **last 12 bits give the offset** within the page.

| Address Field, from Left to Right | Binary Value | How to Use It |
| --- | --- | --- |
| First 10 bits | `0000000110` = `6` | Select entry `6` in the root. |
| Next 10 bits | `0000000011` = `3` | Select entry `3` in the table indicated by the root. |
| Last 12 bits | `111010011010` = `0xE9A` | Advance by this offset within the frame. |

1. Start at the **root** the kernel selected for this process. Read entry `6`. Suppose it points to second-level table A.
2. Go to **table A** and read entry `3`. Suppose the page is present, reads are allowed, and the entry indicates frame `0x2F`.
3. The base of that frame is $\mathtt{0x2F} \times \mathtt{0x1000} = \mathtt{0x2F000}$. Add the offset: $\mathtt{0x2F000} + \mathtt{0xE9A} = \mathtt{0x2FE9A}$. This is the physical address of the byte.

![MMU Walking the Root and Second-Level Page Tables](images/screenshot034.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 176.*

**Checking the calculation.** In a linear table, the page number would be $6 \times 1024 + 3 = 6147$, or `0x1803`. Looking up that entry directly would lead to the same frame, `0x2F`. The two levels change the path used to find the entry.

Walking page tables takes time, so the MMU uses a small cache of recent translations called the **TLB** (Translation Lookaside Buffer). A read at the next address, `0x01803E9B`, still uses page `0x1803`. If the translation is in the TLB, the MMU retrieves frame `0x2F`, checks the permissions, and arrives at `0x2FE9B`. If the translation is missing from the TLB, the page table must be consulted. A page that is present in RAM can therefore cause a **TLB miss** and still be accessed normally after the lookup.

![MMU with a TLB](images/screenshot035.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 177.*

To estimate the cost, suppose a complete access takes 10 ns with a TLB hit and 30 ns when a table walk is required. With 90 hits and 10 misses per 100 accesses, all to pages that are present, the average is $\frac{90 \times 10\,\text{ns} + 10 \times 30\,\text{ns}}{100} = 12\,\text{ns}$.

## Memory Allocation:

Translating an address locates memory that has already been mapped. **Allocating** means finding available space and reserving it for a request. When a program calls `malloc(100)`, the library can supply 100 bytes from an area it already manages. If that area has insufficient space, the library can obtain more virtual space from the kernel. The kernel manages the physical frames that back pages as they are used. Calling `free` makes the block available for reuse by the library. Other blocks in the process may still use the page containing it.

### Address Binding:

- **In the code:** The programmer usually refers to a variable by name but can also specify a known address.
- **At compile time:** The compiler can determine relative locations, such as the position of a variable on the stack.
- **At link time:** The linker combines the modules and associates names with their definitions.
- **At load time:** The system places the program in the process's virtual memory.
- **At run time:** For dynamically allocated data, the address of the block is chosen during execution. The program passes the requested size to `malloc()`, and the allocator looks for a free block that can satisfy the request. If it finds space, it returns the block's address.

![When Addresses Can Be Bound](images/screenshot036.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 193.*

### Allocating and Freeing Blocks:

An **allocator** tracks which parts of memory are free and which are in use. When it gets a request, it looks for a free block large enough for the requested size. If the block is larger than necessary, the allocator can split it and leave the remainder available. When the block is freed, that region becomes available for other requests.

After several allocations and releases, free space can become scattered in gaps of different sizes, making it harder to use.

![Memory Layout Over a Series of Allocations and Releases](images/screenshot037.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 197.*

### Selecting and Reusing Blocks:

Imagine three free gaps of **8, 5, and 10 KiB**, in that order, separated by allocated blocks. A request for 4 KiB fits in all three. Which one should the allocator use?

| Strategy | How It Chooses a Gap | Result for 4 KiB |
| --- | --- | --- |
| First fit | Searches from the beginning and uses the first gap large enough for the request. | Uses the 8 KiB gap, leaving 4 KiB. |
| Next fit | Resumes the search where it left off and uses the first gap large enough. | If it starts at the 5 KiB gap, it uses that gap and leaves 1 KiB. |
| Best fit | Chooses the smallest gap large enough for the request. | Uses the 5 KiB gap, leaving 1 KiB. |
| Worst fit | Chooses the largest available gap. | Uses the 10 KiB gap, leaving 6 KiB. |

If the next request is for **9 contiguous KiB**, the previous choice matters. With first fit or best fit, the 10 KiB gap is still available. With worst fit, the remaining gaps are 8, 5, and 6 KiB. There are 19 KiB free in total, but the largest contiguous region is only 8 KiB. This scattering of free space is **external fragmentation**. **Internal fragmentation** is space left over *inside* an allocated block. If a request for 6 KiB receives a whole 8 KiB block, those extra 2 KiB are unavailable while the block is in use.

**Defragmentation** aims to bring free space together. If two gaps are adjacent, the allocator can record them as one block. If allocated blocks separate the gaps, the system can **compact** memory. Options include shifting allocated blocks to one end in their existing order or moving just one block that fits a gap exactly.

![Compaction Options for Consolidating Free Space](images/screenshot038.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 199.*

> Moving data takes CPU time and requires care with ongoing accesses. If a reference still points to the old address and that address is reused, a write could change the wrong block. Another option is to plan the layout from the start. In the classic model in which the heap and the stack grow from opposite ends of a virtual range, both can use the free space between them. This avoids moving already allocated blocks, though gaps can still appear inside the heap.

### Kernel Allocators:

The kernel needs to handle requests of very different sizes. It may need several contiguous pages for one operation and, right after that, just enough space for a process descriptor. Two allocators can work together to handle these requests:

- **Buddy allocator.** Manages blocks whose sizes are powers of two. To satisfy a 6 KiB request from 32 KiB of free space, it splits the block into two 16 KiB halves and splits one half into two 8 KiB blocks. It supplies one 8 KiB block. When that block is freed, it can be merged back into a 16 KiB block if the other half from the same split is also free.

![Splitting and Merging Blocks in the Buddy Allocator](images/screenshot039.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 201.*

- **Slab allocator.** Takes advantage of the fact that the kernel creates and frees many objects of the same type. It arranges one or more pages into slots sized for those objects. When a process descriptor is freed, its slot can hold another descriptor. The buddy allocator can supply the pages, and the slab allocator can handle multiple small requests within them.

![Pages Divided into Reusable Slots in the Slab Allocator](images/screenshot040.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 202.*

## Demand Paging:

Reserving a virtual region lets a process use it, but its pages may receive physical frames only upon access. This is **demand paging**. Imagine the editor has mapped a large file into a memory region. Reading the first paragraph may load only the pages needed for that part of the file.

### Page Fault:

1. The process tries to read an address. Translation indicates that the page is absent from RAM. The CPU stops the attempt and passes control to the kernel. A **page fault** has occurred.
2. The kernel checks the process's memory map. If the region is valid and permits reads, the kernel determines how to obtain its contents. It can prepare a zero-filled page, fetch part of a file, or retrieve data from **swap space**, which temporarily holds pages removed from RAM. Invalid access can cause an error for the process.
3. The kernel obtains a frame. If it needs to evict another page, it considers what will happen to that page's data. A clean file-backed page can be discarded. Changes that must survive eviction have to be preserved.
4. Once the contents are ready, the kernel updates the mapping and the instruction can be retried. If the task had to wait for storage, the CPU could run another task in the meantime.

![Flow of Paging to Disk](images/screenshot041.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 209.*

**How much does a fault cost?** Suppose a normal access takes 60 ns and a storage read adds 6 ms. If one in 100,000 accesses requires this read, the average extra cost is $\frac{6\,000\,000\,\text{ns}}{100\,000} = 60\,\text{ns}$ per access. The average rises from **60 to 120 ns**. This calculation accounts for the extra read. If a modified victim page must be written out, that cost also contributes to the average.

### Page Replacement:

When a frame must be freed, the page chosen for eviction is the **victim**. To compare choices, we use a **reference string**, the sequence of pages accessed. The example below starts with three empty frames. Each cell shows their contents after the access in the same physical order. **F** marks a fault, including during the initial filling of the frames.

| Page Accessed | FIFO | LRU | Optimal |
| --- | --- | --- | --- |
| `1` | `1 – –` F | `1 – –` F | `1 – –` F |
| `2` | `1 2 –` F | `1 2 –` F | `1 2 –` F |
| `3` | `1 2 3` F | `1 2 3` F | `1 2 3` F |
| `1` | `1 2 3` | `1 2 3` | `1 2 3` |
| `4` | `4 2 3` F | `1 4 3` F | `1 2 4` F |
| `1` | `4 1 3` F | `1 4 3` | `1 2 4` |
| `2` | `4 1 2` F | `1 4 2` F | `1 2 4` |
| `3` | `3 1 2` F | `1 3 2` F | `3 2 4` F |
| `4` | `3 4 2` F | `4 3 2` F | `3 2 4` |
| **Faults** | **8** | **7** | **5** |

The first replacement choice comes when `4` arrives. **FIFO** evicts `1`, the first page loaded. The recent access to `1` left its position in the arrival queue unchanged. **LRU** (Least Recently Used) evicts `2`. Looking back, that page has gone the longest without an access. The **optimal policy** evicts `3`. Looking ahead, it is the last of the three pages to be used again. In the simulation, future accesses are known, so the optimal policy serves as a benchmark. Another simple policy chooses a victim at random from the eligible pages.

Maintaining the exact LRU order takes work on each access. Some **approximations** use the bits stored in page table entries:

- **Second chance or clock.** A pointer moves through the candidates in a circle. When it finds a reference bit set to `1`, it clears the bit and advances. The first candidate it finds with a `0` can be evicted. The next search resumes after that victim.

![Clock Algorithm](images/screenshot042.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 217.*

- **NRU** (Not Recently Used). Uses the pair `(referenced, modified)`. It looks for a victim in the first available class in this order: `(0,0)`, `(0,1)`, `(1,0)`, `(1,1)`. The reference bit is cleared periodically so it can indicate recent use again.
- **Aging.** At each interval, it shifts the history bits one position to the right and inserts that interval's reference bit at the left. In four bits, `1000` records a more recent access than `0001`. The lowest value is a candidate for eviction.

> With FIFO, for some reference strings, increasing the number of frames increases the number of faults. This is known as **Belady's anomaly**.

## Sharing and Copying:

Two virtual pages, even with different numbers in different processes, can point to the **same physical frame**. Several instances of the editor can therefore execute a library's instructions while keeping a single copy of the code in RAM. Processes can also exchange data in a writable shared region. If they modify the same content, they must coordinate their accesses as with any shared-memory communication.

**Copy-on-write** (COW) lets processes start with identical data and make a private copy only when someone needs to modify it. In a system that uses this technique when creating a child with `fork()`, consider a page that holds the value `8`:

1. The parent and child have separate virtual address spaces. Both page table entries point to frame A, which holds `8`, and the kernel protects the page from direct writes.
2. The child tries to write `9`. The protection triggers an exception. The kernel recognizes that the region allows private writes and that the frame is still shared.
3. The kernel copies A to frame B, updates the child's entry, and lets the child retry the write. The child now reads `9` from B. The parent still reads `8` from A.

![Pages Initially Shared Between Processes and Copied on a Write](images/screenshot043.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 230.*

**Memory-mapped files** associate file positions with virtual addresses. Once the file is mapped, a program can access its bytes as it would access an array. The operating system can load the pages as they are used. With a **shared** mapping, processes that map the same region can see changes, and the changes can reach the file. With a **private** mapping, the process can change its own copy without changing the original file. A change can be visible in RAM before it reaches storage.

## Locality and Performance:

Two programs can read the same bytes and take different amounts of time because of the order of their reads. In C, a matrix is stored in **row-major order**. Imagine a matrix with 4096 rows and 4096 one-byte elements per row, starting at the beginning of a 4 KiB page. Each row then occupies exactly one page.

| Traversal | First Accesses | What Happens |
| --- | --- | --- |
| By rows | `m[0][0]`, `m[0][1]`, `m[0][2]` | Advances one byte at a time. One translation serves the whole row. Nearby data brought into the cache tends to be used soon. |
| By columns | `m[0][0]`, `m[1][0]`, `m[2][0]` | Jumps 4096 bytes at a time. It accesses 4096 distinct pages before returning to the first row to read `m[0][1]`. |

Accessing nearby locations takes advantage of **spatial locality**. Reusing the same data soon takes advantage of **temporal locality**, as when looking up the same small table in each iteration. For this matrix, putting the column index in the innermost loop favors traversal by rows. Even when the whole matrix fits in RAM, the order matters to the cache and TLB.

![Organization of a Process's Virtual Address Space](images/screenshot044.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 181.*

The **working set** is the set of distinct pages the process used during a recent window. In the sequence `1, 2, 1, 3, 4`, consider windows of three accesses. In the window `1, 2, 1`, the set is `{1, 2}`. In the next window, `2, 1, 3`, it becomes `{1, 2, 3}`. With only two frames, the system now has to make a choice if all three pages are used again.

If active processes repeatedly need more pages than fit in RAM, the system can spend much of its time evicting and reloading pages it still needs. This is called **thrashing**. A program can reduce its working set by processing part of the data at a time. The OS can reduce the number of tasks competing for memory at once so the remaining tasks can make progress.

---

# 5. Input and Output

## Devices and Controllers:

When you press a key, the editor needs to know which key you pressed. **Input and output (I/O)** covers the operations through which a computer exchanges data with devices. A keyboard provides input, a screen produces output, and a storage drive does both.

On the way from the key to the editor, the **device** detects the physical action. The **controller** makes that information available to the rest of the computer and can hold it temporarily in a **buffer**, an area where data waits. The **bus**, such as USB, is part of the connection that carries commands and data. On the operating system side, a program called a **driver** knows the controller's interface and how to retrieve the event. The editor can receive the keystroke without knowing the keyboard model.

## Interfaces and Drivers:

An application can request a file read with `read()`, specifying which file to read, where to put the data, and how many bytes to request. The **file system** determines which part of the file the request refers to. If the device must be accessed, the kernel forwards the request to the driver, which prepares commands the controller understands. The application receives the number of bytes read or an error indication. The same call can return fewer bytes than the application requested.

![I/O Layers](images/screenshot045.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 249.*

The interface an application gets depends on which operations make sense for each **device class**:

| Class | Access Method | Example |
| --- | --- | --- |
| Character | Consumes or produces a byte stream. | Read the next input from a terminal. |
| Block | Reads or writes units at identifiable positions. | Return to the same block on an SSD and read it again. |
| Network | Sends and receives units of data over a network interface. | Receive an Ethernet frame. |
| Graphics | Sends drawing commands and manipulates areas that contain images. | Ask the GPU to render an image. |

On the hardware side, a simple interface provides **control, status, and data registers**. Imagine reading a sensor. The driver writes the “start measurement” command to the control register, checks the status register to see whether the measurement is complete, and reads the result from the data register. These are three distinct operations on the same controller.

The CPU can access these registers through **I/O ports**, using dedicated instructions and addresses, or through **memory-mapped I/O** (MMIO). With MMIO, a range in the physical address map corresponds to the device. Writing to an address in that range can start the measurement. Writing to a location in RAM used as a buffer stores the value. The physical address map determines which component responds to the access.

## Polling and Interrupts:

After starting a measurement, how does the driver find out that the result is ready?

| Method | How It Finds Out | Consequence |
| --- | --- | --- |
| **Polling** | The driver has the CPU read the status register. | A polling loop may be worthwhile for a short wait. Continuous checks occupy the CPU. Spacing them out may delay detection. |
| **Interrupt** | The controller signals an event through an interrupt request (IRQ). The CPU transfers control to a kernel routine that checks the cause. | The CPU can run another task while the device works. Each interrupt needs to be handled. |

When network data arrives, for example, the immediate handler identifies its source, acknowledges the event to the controller, and records the work that needs to be done. Work that can wait, such as processing received data or notifying a task, can be deferred. This reduces the time spent handling the most urgent part of the event.

A **blocking read** describes what happens to the task requesting data. The task can wait. How the kernel is notified is a separate decision. A task can remain blocked while the CPU runs another and the device prepares an interrupt. When the data arrives, the waiting task can become **ready**. It resumes when the scheduler gives it the CPU.

## Data Transfer and DMA:

Learning that data is available solves the notification problem. The bytes still have to move. In **programmed I/O**, the CPU executes the instructions that perform the transfer. For a simple device, it reads a value from the data register and writes it into the destination buffer. When there are many bytes, the CPU has to repeat that sequence.

With **direct memory access** (DMA), the device controller or a DMA controller can transfer data between the device and RAM. Here is how a read from storage works:

1. The driver prepares a buffer and tells the controller where to write, how many bytes to transfer, and in which direction. The address must be usable by the device. The application's virtual pointer alone cannot identify the destination for the controller.
2. The controller writes the data to the RAM region prepared for the operation. That region must remain available until the transfer ends. The CPU is free to execute other instructions.
3. The controller records completion. The driver learns the outcome through an interrupt or by polling the status and checks whether the transfer succeeded.

![How Direct Memory Access Works](images/screenshot046.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 257.*

“**DMA with interrupts**” describes two parts of the same request. DMA moves the bytes. The interrupt signals that an event needs to be checked.

## Input and Output Performance:

Consider a blocking read of 4 KiB from a regular file. Before requesting data from the SSD, the kernel can check its **file cache**, an area of RAM that retains the contents of files in use. This is separate from the small cache inside the processor described at the start of Chapter 4. If the requested part is already in that area of RAM, the kernel can copy the bytes to the application's buffer and complete the call.

If the data needs to come from the SSD, the same request follows these steps on a system that uses DMA and interrupts:

1. **Request.** The kernel identifies the relevant portion of the file, and the driver prepares space in RAM and sends a command to the controller.
2. **Wait and transfer.** The task that called `read()` can block. The controller transfers the data to RAM using DMA while the CPU can run another task.
3. **Completion.** An interrupt notifies the kernel. The driver checks the result, and the waiting task can return to the ready queue.
4. **Return.** When the task resumes, the kernel can finish copying the data into the application's buffer and return the number of bytes read.

The size and order of requests affect their cost. Reading **4 KiB at once** or making **4096 one-byte calls** retrieves the same amount of data. In the second case, the program enters and leaves the kernel thousands of times. If the data is already in the file cache, the kernel can handle those calls without new physical reads. When investigating a slow read, it helps to distinguish three measurements: **how many calls the program made, how many bytes it transferred, and how often it had to wait for the device**.

---

# 6. Files

## Files and File Systems:

A **file** is a sequence of bytes that can be given a name. In `notas.txt`, the grades entered by the instructor are the **contents**. The file's size, owner, permissions, and last modification date are **metadata**, information the system maintains about the file.

The **file system** organizes files and directories on a storage volume. It maintains the records needed to find a file by name, look up its metadata, and locate the blocks that store its contents. A program can therefore read a file as a sequence of bytes even when its blocks are far apart on the device.

For example, when opening `aulas/notas.txt`, the OS looks in the `aulas` directory and finds the entry for `notas.txt`. Later, when the program requests part of the file, the file system uses the file's records to identify which blocks contain the requested bytes.

> **FAT32**, **NTFS**, and **ext4** are file systems that organize those records differently. A **file format**, such as PDF, defines how to interpret the contents. The same PDF document can be stored on any of the three file systems.

## Directories, Paths, and Links:

A **directory** (or folder) associates names with files and other directories. To locate `/aulas/so/notas.txt`, the OS starts from the root `/`, looks for `aulas`, finds `so` within it, and finally looks for `notas.txt`. This is an **absolute path**. If the current directory is already `/aulas`, the **relative path** `so/notas.txt` reaches the same file. The symbol `.` represents the current directory, and `..` represents its parent.

![Directory Tree and Path Resolution from the Root](images/screenshot047.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. ___.*

A file can also be reached through more than one name:

- **Hard link:** Another directory entry for the same file. If `turma.txt` is a hard link to `notas.txt`, removing the name `notas.txt` still leaves the contents accessible through `turma.txt`.
- **Symbolic link** (soft link): Stores a path to follow. If the path is `notas.txt` and that name is removed, the link remains but no longer has a valid target.

## Opening and Accessing Files:

When a process calls `open()`, it supplies the path and the desired access mode. The OS finds the file, checks permissions, and returns a **file descriptor** if the open succeeds. The process uses that descriptor to read or write without traversing the path for each operation. When it is done, it releases the descriptor with `close()`.

With **sequential access**, each read advances the position in the file. If the first `read()` reads 100 bytes from position 0, the next one starts at position 100. With **direct access**, the process can jump to a specific position, for example with `lseek()`, and start reading from there.

**Permissions** define who can read, write, or execute the file. In Unix-like systems, permissions can differ for the owner, group, and other users. If two processes have write permission and need to update the same part of a file, they can use a **lock** to coordinate their changes.

## Volumes and Blocks:

A storage device such as an SSD can be divided into **partitions**. A partition can contain a **volume**, an area of storage the OS treats as a unit. **Mounting** a volume makes its file system accessible at a path. In Linux, for example, if a USB drive is mounted at `/mnt/dados`, its files can be accessed from that directory.

A program sees a file as a sequence of bytes, but the file system organizes its contents into **blocks**. With 4 KiB (4096-byte) blocks and numbering from zero, positions 0 through 4095 belong to block 0 of the file. Position 4096 is the first byte of block 1. To perform the read, the system needs to find where that block is on the volume.

## File Allocation:

Imagine a file with three blocks. The **allocation** strategy determines how to locate each one and what happens when the file needs to grow.

- **Contiguous allocation.** The blocks occupy consecutive positions. If the first is at position 20 on the volume, the third is at 22. The file can grow in place if there is free space immediately after it.

![File Blocks with Contiguous Allocation](images/screenshot048.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 319.*

- **Linked allocation.** Each block in the chain points to the next one, and the last marks the end. If the chain is `20 → 8 → 35`, following two links reaches block 35. In the FAT family, which includes FAT32, these links are collected in a table.

![Following the Blocks of a File with Linked Allocation](images/screenshot049.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 321.*

- **Indexed allocation.** An index records where the file's blocks are. If the entries are `20, 8, 35`, the third points directly to block 35.

![Index Showing the Locations of a File's Blocks](images/screenshot050.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 323.*

- **Extent-based allocation.** Each **extent** describes a sequence of contiguous blocks by its starting position and block count. If the first extent starts at 20 and contains two blocks, and the next starts at 35, the third block of the file is at 35.

![File Stored in Extents of Contiguous Blocks](images/screenshot051.png)<br>
*Source: MAZIERO, Carlos A. Sistemas Operacionais: Conceitos e Mecanismos, 1st ed., 2019, p. 328.*

In **ext4**, a structure called an inode holds file metadata and can identify the file's extents. To locate free space, the system maintains a **bitmap** in which each bit indicates whether a block is free or in use. When growing the file, the system checks the bitmap and marks the blocks it has reserved.

## Writes and Recovery:

Writing a file can require several changes, such as writing its contents, updating its size, and marking which blocks are in use. With **write-back**, a write call can return while the data is still in the OS cache. If power fails before all the changes reach storage, a block may, for example, be marked as in use even though no file points to it.

A **file system check** looks for such inconsistencies by comparing directories, metadata, and free-space records. File systems such as ext4 also use a **journal** to record metadata changes before applying them in their final locations. After a failure, the system checks the journal to recover a consistent state. The most recent contents that were only in RAM may be lost.

> Some systems use **copy-on-write**. They write modified blocks to another location before updating the references to point to the new version.

---

# 7. Security

## What the OS Protects:

Consider the grade file for a class. The instructor cares about who can read the grades, who can change them, and whether the file will be accessible at the end of the semester. These three concerns correspond to security properties:

- **Confidentiality:** Only authorized people can read the grades.
- **Integrity:** The grades must stay accurate and be protected from unauthorized or accidental changes.
- **Availability:** Authorized people need to be able to access the file when needed.

## Threats, Vulnerabilities, and Attacks:

The possibility of someone changing a grade without permission is a **threat** to the file's integrity. If the file mistakenly allows anyone to write to it, that setting is a **vulnerability**. The vulnerability exists even if nobody has changed the contents.

An **attack** occurs when someone tries to exploit the flaw. For example, a student notices they can edit the file and tries to raise their own grade. If the write succeeds, the file's integrity has been compromised.

## Permissions and Privileges:

When a program tries to open the file, the OS considers the identity associated with the process, the requested operation, and the file's permissions. If the teaching assistant has read-only permission, their editor can open it for viewing. The OS denies an attempt to open it for writing. The instructor can enter a correction because they have write permission.

Giving the teaching assistant only the access needed to read the grades applies the **principle of least privilege**. The same idea applies to programs. If a process only needs to read the file to generate a report, read permission is enough to complete the task and prevents a program error from changing the grades.

---

# Sources

- MAZIERO, Carlos A. *Sistemas Operacionais: Conceitos e Mecanismos*. 1st ed. Curitiba: Editora UFPR, 2019.
- MACHADO, Francis Berenger; MAIA, Luiz Paulo. *Arquitetura de Sistemas Operacionais*. 5th ed. Rio de Janeiro: LTC, 2013.
- ANDRADE, Michelle Hanne Soares de. *Disciplina: Sistemas Operacionais*. Undergraduate program in Computer Engineering - Centro Federal de Educação Tecnológica de Minas Gerais (CEFET-MG), 2026.
- ARPACI-DUSSEAU, Remzi H.; ARPACI-DUSSEAU, Andrea C. *Operating Systems: Three Easy Pieces*. Version 1.10. Madison: Arpaci-Dusseau Books, 2023. Available at: [https://pages.cs.wisc.edu/~remzi/OSTEP/](https://pages.cs.wisc.edu/~remzi/OSTEP/). Accessed: Oct. 8, 2026.
- LINUX MAN-PAGES PROJECT. *Linux manual pages*. Version 6.19. \[N. p.\]: Michael Kerrisk, 2026. Available at: [https://man7.org/linux/man-pages/](https://man7.org/linux/man-pages/). Accessed: Oct. 8, 2026.
- THE OPEN GROUP; INSTITUTE OF ELECTRICAL AND ELECTRONICS ENGINEERS (IEEE). *POSIX Programmer’s Manual*. Piscataway: IEEE; The Open Group, 2018. Available at: [https://man7.org/linux/man-pages/man3/pthread_cond_wait.3p.html](https://man7.org/linux/man-pages/man3/pthread_cond_wait.3p.html). Accessed: Oct. 8, 2026.
- DOCKER. *Resource constraints*. Palo Alto: Docker Inc., 2026. Available at: [https://docs.docker.com/engine/containers/resource_constraints/](https://docs.docker.com/engine/containers/resource_constraints/). Accessed: Oct. 8, 2026.
- ORACLE. *Synchronized Methods*. In: *The Java Tutorials*. Austin: Oracle, 2024. Available at: [https://docs.oracle.com/javase/tutorial/essential/concurrency/syncmeth.html](https://docs.oracle.com/javase/tutorial/essential/concurrency/syncmeth.html). Accessed: Oct. 8, 2026.
- MIRAGEOS. *MirageOS*. San Francisco: The Linux Foundation, 2026. Available at: [https://mirage.io/](https://mirage.io/). Accessed: Oct. 8, 2026.
