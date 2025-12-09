# Design Document - Project #2: Ping, Pong

**Student ID:** 2021-18641  
**Name:** Hadong Lee  

---

## 1. New data structures

### 1.1 Layout of modified data structures
```
enum {
  MCALL_PING = 0,
  MCALL_PONG = 1,
};

struct hart_ipi_t {
  volatile uint64 cnt;     // number of received software interrupts
  volatile uint64 arg_a0;  // first argument of ecall from S-mode
  volatile uint64 arg_a7;  // syscall number of ecall from S-mode
  char mstack[256];
};

struct m_ipi_page_t {
  struct hart_ipi_t hart[NCPU];

  char pad[4096 - sizeof(struct hart_ipi_t) * NCPU];
} __attribute__((aligned(4096)));
```

- I added enum to explicitly manage M mode ecall number.
- I changed m_ipi_page_t to have hart_ipi_t[NCPU], and change pad to use sizeof(hart_ipi_t).
- In hart_ipi_t, there're cnt, arg_a0, arg_a7, and mstack[256]

### 1.2 Necessity and Contribution of those data structures
- arg_a0 and arg_a7 are used to backup values of register a0, a7 from S mode. 
- mstack is used as stack pointer of m mode function call
- those three variables are used as we call ipi_handler  (which is implemented in ipi.c) in the machinevec.S 


## 2. Algorithm design

### 2.0 Flow overview
1. **User space → S-mode syscall**  
   `ping()` and `pong()` invoke `sys_ping/sys_pong`, which place the hart ID in `a0` and the M-mode call number in `a7`, then execute `ecall`.
2. **S-mode trap entry**  
   Because the kernel cleared `medeleg` for ECALL-from-S, the trap vector jumps to `machinevec` in M-mode.
3. **Machine stub prologue**  
   `machinevec` swaps `sp` with `mscratch`, allocates a 128-byte frame on the per-hart M stack, and spills all caller-saved registers. It also copies the original `a0/a7` values to `m_ipi_page.hart[hart_id].arg_a0/arg_a7`.
4. **C handler logic**  
   `ipi_handler()` reads `mcause`.  
   - If it is a machine software interrupt (MSIP), it increments the per-hart counter and clears the CLINT bit.  
   - If it is an ECALL, it validates the target hart, performs the ping/pong work (including self-ping special handling), writes the result into `m_ipi_page.hart[hart_id].arg_a0`, and advances `mepc` by 4.
5. **Machine stub epilogue**  
   Back in assembly, `machinevec` reloads `a0/a7` from the per-hart page (so the syscall result is returned) and restores the rest of the spilled registers before executing `mret`.
6. **Return to S-mode**  
   Control resumes in the S-mode kernel (or user code if the syscall was invoked from user space) with all caller-saved registers intact, so the scheduler and user programs continue executing as if nothing happened.

### 2.1 Corner cases and the strategies to address them.
- **Nested and bursty IPIs:** Machine-mode entry happens asynchronously while S-mode may hold locks. To avoid corrupting caller state, the trap stub saves every caller-saved register on the per-hart M stack before calling the C handler and restores them on exit.  
- **Invalid hart arguments:** M-mode handler treat out-of-range hart IDs as `-1` errors. The handler leaves the MSIP array untouched in that case.  

### 2.2 Optimizations applied to improve code efficiency(time, space)
- **Per-hart bookkeeping page:** Reusing a single 4 KB page for all per-hart state

## 3. Testing and validation

### 3.1 Test cases to validate the implementation
- `ping <hart> 100` for all existing harts (0–3) to verify simple delivery and counting.  
- `ping <hart> 1000~100000` repeated across all harts to stress bursty delivery and check that no panic appears.  
- `pong <hart>` after the above bursts to confirm counters match the number of delivered IPIs.  
- `ping <hart> <count>` with invalid hart IDs (e.g., 4 or -1) to ensure the syscall returns `-1` and no MSIP is touched.  

### 3.2 Verification of the correct handling on the corner cases mentioned in Section 2.1
- High-rate IPIs: running 1000 to 100000-iteration ping bursts on all harts shows no scheduler panic and consistent counters.  
- Invalid hart IDs: user-level tests confirm `sys_ping`/`sys_pong` return `-1` and no counters change.

### 3.3 Part of the project that comsumed most of time and reason
- Debugging the machine-mode trap path consumed the most time. First version didn't save registers, so panic by illegal instruction happened. And then next versions only saved `ra`, then `panic: sched locks` happened for 100000+ counts. As interrupt can happen inside of user or system level logic, so all caller-saved regiser should have been saved. 
