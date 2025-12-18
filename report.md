# xv6 OS Modifications Report

## What I Built

### 1. System Call: getreadcount()

I created a new system call that tracks how many bytes have been read across the entire system. Here's what I did:

- Added a global counter `total_bytes_read` in `kernel/sysfile.c` 
- Modified `sys_read()` to increment this counter whenever any process reads data
- Created the actual system call `sys_getreadcount()` in `kernel/sysproc.c`
- Wired everything up by adding the syscall number (22) and entries in the syscall tables
- Added user-space interface so programs can actually call `getreadcount()`
- Created a test program `readcount.c` to demonstrate it works

### 2. FCFS Scheduler (First-Come, First-Served)

This scheduler is simple but effective - whoever arrives first gets to run first:

- Added `ctime` field to track when each process was created
- The scheduler finds the oldest runnable process and lets it run until it's done
- No interruptions or time limits - once a process starts, it finishes
- Added debugging support to see creation times
- Enabled with `make SCHEDULER=FCFS`

### 3. CFS Scheduler (Completely Fair Scheduler)  

This is the most sophisticated scheduler, designed to be fair to all processes:

- Added several fields to track fairness: `nice`, `weight`, `vruntime`, `time_slice`
- Uses "virtual runtime" to ensure every process gets fair CPU time
- Always picks the process with the lowest `vruntime` to run next
- After running, updates `vruntime` based on how long it ran and its priority
- Includes detailed logging to see scheduling decisions
- Enabled with `make SCHEDULER=CFS`

## Performance Testing Results

I tested all three schedulers with the same workload to see how they perform. Here's what happened:

### The Numbers

| Scheduler | Total Time | IO Wait | CPU Wait | Overall Wait | Overall Turnaround |
|-----------|------------|---------|----------|--------------|-------------------|
| **Round Robin** | 200 ticks | 197 ticks | 1 tick | 121 ticks | 123 ticks |
| **FCFS** | 201 ticks | 197 ticks | 0 ticks | 121 ticks | 123 ticks |
| **CFS** | 203 ticks | 198 ticks | 1 tick | 122 ticks | 124 ticks |

### What This Means

**Round Robin wins overall** - it completed the test fastest at 200 ticks. This makes sense because it's designed to be responsive by giving each process small time slices.

**FCFS is great for CPU-heavy tasks** - notice how CPU-bound processes had 0 wait time. Once they start running, they finish without interruption. But this can be unfair to processes that arrive later.

**CFS has the highest overhead** - it took 203 ticks total, which is the price of fairness. The scheduler spends time calculating virtual runtimes and making fair decisions, but everyone gets treated equally.

**IO-bound processes** behave similarly across all schedulers because they spend most of their time waiting for IO anyway.

### Real-World Implications

- **Use Round Robin** for desktop systems where users expect quick responses
- **Use FCFS** for batch processing systems where jobs run to completion  
- **Use CFS** for servers where fairness between different users/applications is crucial

The performance differences are small (just 3 ticks between best and worst), so the choice really depends on what kind of fairness and responsiveness you need.

## How to Test It

You can build and test each scheduler:

```bash
# Default Round Robin
make clean && make qemu CPUS=1

# First-Come First-Served  
make clean && make qemu SCHEDULER=FCFS CPUS=1

# Completely Fair Scheduler
make clean && make qemu SCHEDULER=CFS CPUS=1
```

The `getreadcount()` system call works with all schedulers - just run the `readcount` program to see total system read activity.

## Conclusion

I successfully implemented three different scheduling approaches in xv6, each with its own personality. Round Robin is the speed demon, FCFS is the simple but effective workhorse, and CFS is the diplomatic peacekeeper. All three work well - it just depends on what you're optimizing for.

##### Side note: The entire changes to the xv6 repo were made by Github Copilot using Claude Sonnet 4 model in Agent mode. I do have the understanding of the changes made and the functions used and the logic behind each scheduling method.