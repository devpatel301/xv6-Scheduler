# xv6 Scheduler

Custom CPU scheduling implementations for the xv6 operating system, including First Come First Serve (FCFS) and Completely Fair Scheduler (CFS). Also includes a new system call `getreadcount()` to track total bytes read across all processes.

## Overview

This project modifies the xv6 RISC-V operating system to implement multiple scheduling algorithms, demonstrating how different scheduling policies affect process execution, fairness, and system performance.

> **Course Project**: Operating Systems and Networks (OSN)  
> Mini Project 1

## Features

### System Call: getreadcount()
A new system call that returns the total number of bytes read by `read()` across all processes since boot.

### Scheduling Algorithms

| Scheduler | Description | Use Case |
|-----------|-------------|----------|
| **Round Robin** | Default xv6 scheduler, time-sliced execution | General purpose, responsive |
| **FCFS** | First Come First Serve, non-preemptive | Batch processing |
| **CFS** | Completely Fair Scheduler with virtual runtime | Server workloads, fairness critical |

## Project Structure

```
xv6-Scheduler/
|-- readcount.c              # Test program for getreadcount syscall
|-- schedulertest.c          # Performance benchmark for schedulers
|-- xv6_modifications.patch  # All kernel modifications as a patch
|-- report.md                # Implementation details and benchmarks
+-- README.md                # This file
```

## Building and Running

### Prerequisites
- RISC-V GNU toolchain
- QEMU with RISC-V support
- xv6-riscv source code

### Apply the Patch
```bash
# Clone xv6-riscv
git clone https://github.com/mit-pdos/xv6-riscv.git
cd xv6-riscv

# Apply modifications
git apply ../xv6_modifications.patch
```

### Compile with Different Schedulers
```bash
# Default Round Robin
make clean && make qemu CPUS=1

# First Come First Serve
make clean && make qemu SCHEDULER=FCFS CPUS=1

# Completely Fair Scheduler
make clean && make qemu SCHEDULER=CFS CPUS=1
```

## Implementation Details

### Part A: getreadcount() System Call

Tracks total bytes read system-wide:

```c
// Global counter in kernel/kalloc.c
uint64 total_bytes_read = 0;

// Incremented in sys_read() for every successful read
if (r > 0) {
    total_bytes_read += r;
}

// System call returns current count
uint64 sys_getreadcount(void) {
    return total_bytes_read;
}
```

**Testing:**
```bash
$ readcount
Initial read count: 12543
Final read count: 12643
Difference: 100 bytes
SUCCESS: Read count increased correctly
```

### Part B1: FCFS Scheduler

Non-preemptive scheduling based on arrival time:

- Each process gets a `creation_time` when allocated
- Scheduler always picks the RUNNABLE process with earliest creation time
- Process runs until completion (no preemption)

```c
// Find process with earliest creation time
for (p = proc; p < &proc[NPROC]; p++) {
    if (p->state == RUNNABLE) {
        if (earliest_proc == 0 || p->creation_time < earliest_time) {
            earliest_proc = p;
            earliest_time = p->creation_time;
        }
    }
}
```

### Part B2: CFS Scheduler

Fair scheduling using virtual runtime:

**Process Fields Added:**
```c
struct proc {
    // ... existing fields ...
    uint64 creation_time;  // For FCFS
    int nice;              // Priority (-20 to 19)
    int weight;            // Calculated from nice
    uint64 vruntime;       // Virtual runtime
    int time_slice;        // Current time slice
};
```

**Weight Calculation:**
```
weight = 1024 / (1.25 ^ nice)

Nice -20: weight = 88761 (highest priority)
Nice   0: weight = 1024  (default)
Nice  19: weight = 15    (lowest priority)
```

**Virtual Runtime Update:**
```c
// After process runs for its time slice
vruntime += (time_slice * 1024) / weight
```

Higher weight processes accumulate vruntime slower, getting more CPU time.

**Time Slice Calculation:**
```c
#define TARGET_LATENCY  48  // ticks
#define MIN_TIME_SLICE  3   // ticks

time_slice = TARGET_LATENCY / num_runnable_processes;
if (time_slice < MIN_TIME_SLICE)
    time_slice = MIN_TIME_SLICE;
```

**Scheduling Decision:**
```
[Scheduler Tick]
PID: 3 | vRuntime: 200
PID: 4 | vRuntime: 150
PID: 5 | vRuntime: 180
--> Scheduling PID 4 (lowest vRuntime)
```

## Performance Comparison

Tested with `schedulertest` (13 processes: 8 IO-bound, 5 CPU-bound):

| Scheduler | Total Time | IO Wait | CPU Wait | Overall Wait | Turnaround |
|-----------|------------|---------|----------|--------------|------------|
| **Round Robin** | 200 ticks | 197 ticks | 1 tick | 121 ticks | 123 ticks |
| **FCFS** | 201 ticks | 197 ticks | 0 ticks | 121 ticks | 123 ticks |
| **CFS** | 203 ticks | 198 ticks | 1 tick | 122 ticks | 124 ticks |

### Analysis

**Round Robin** 
- Best overall throughput (200 ticks)
- Good responsiveness due to time slicing
- Fair for interactive workloads

**FCFS**
- Zero CPU wait time for CPU-bound processes
- Simple implementation, no preemption overhead
- Can cause convoy effect (short jobs wait behind long jobs)

**CFS**
- Highest overhead (203 ticks) due to vruntime calculations
- Guarantees fairness across all processes
- Best for multi-user systems where fairness matters

## Debugging

Use `Ctrl+P` in xv6 to dump process information:

**Round Robin:**
```
1 sleeping init
2 sleeping sh
3 runnable myprocess
```

**FCFS:**
```
1 sleeping init (creation time: 1)
2 sleeping sh (creation time: 2)
3 runnable myprocess (creation time: 5)
```

**CFS:**
```
1 sleeping init nice=0 vruntime=1000
2 sleeping sh nice=0 vruntime=1200
3 runnable myprocess nice=0 vruntime=800
```

## Files Modified in xv6

| File | Changes |
|------|---------|
| `kernel/proc.h` | Added scheduler fields to struct proc |
| `kernel/proc.c` | Implemented FCFS and CFS schedulers |
| `kernel/param.h` | Added CFS constants |
| `kernel/kalloc.c` | Global read counter |
| `kernel/sysfile.c` | Track bytes in sys_read |
| `kernel/sysproc.c` | getreadcount and sleep syscalls |
| `kernel/syscall.c` | Syscall table entries |
| `kernel/syscall.h` | Syscall numbers |
| `user/user.h` | User-space syscall declarations |
| `user/usys.pl` | Syscall stubs |
| `Makefile` | SCHEDULER macro support |

## Learning Resources

### xv6 Documentation
- [xv6 Book](https://pdos.csail.mit.edu/6.828/2023/xv6/book-riscv-rev3.pdf)
- [xv6 Source Code](https://github.com/mit-pdos/xv6-riscv)

### Scheduling Algorithms
- [Linux CFS Scheduler](https://www.kernel.org/doc/html/latest/scheduler/sched-design-CFS.html)
- [Understanding the Linux Scheduler](https://developer.ibm.com/tutorials/l-completely-fair-scheduler/)

### Operating Systems
- [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)
- [RISC-V Privileged Architecture](https://riscv.org/technical/specifications/)

## License

This project was developed as part of the Operating Systems and Networks course curriculum.
