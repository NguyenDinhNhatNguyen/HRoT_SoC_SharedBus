# HRoT_SoC_SharedBus - Architecture specification

> Owner: Nguyên. Updated: 22/12/2026. Status: design only, no RTL changed yet. Plan items: C-1 (this specification). C-2 and C-3 (core survey and implementation) belong to Phát.
> Baseline: `HRoT_SoC` at the tag `do-an-2-final`. Addresses and registers of the baseline are in `SoC_Memory_Map.md`, known limits in `Security_Model.md`. Items marked TBD are not decided or not measured.

## 1. Purpose and scope

The baseline isolates the two cores by physical bus separation and a Firewall. This variant puts both cores on one bus and isolates them by privilege mode and PMP.

| In scope | Out of scope |
| --- | --- |
| One bus for both cores | Secure Monitor, PUF or TRNG, hardware Ascon |
| User mode, the related CSRs and PMP in the core | Debug, glitch detection |
| PMP replacing the Firewall, Mailbox kept | |
| Comparison with the baseline in area, power and security level, measured | |

## 2. Baseline facts

- The core has machine mode only. The CSRs in `rtl/core/CSR_Unit.v` are `mstatus`, `misa`, `mie`, `mtvec`, `mscratch`, `mepc`, `mcause`, `mtval`, `mip` and the four read-only ID registers. There is no PMP CSR and no privilege level (known limit L7 in `Security_Model.md`).
- The two zones use overlapping addresses because they are on separate buses:

| Address | Secure bus | Normal bus |
| --- | --- | --- |
| `0x1000_0000` | Secure RAM, 8 KB | Normal RAM, 4 KB |
| `0x4000_0000` | AXI to APB bridge, 64 KB | UART1 |
| `0x4000_1000` | UART0 | GPIO1 |
| `0x4000_2000` | free | TIMER1 |
| `0x4000_3000` | free | Mailbox (Normal side) |

A shared map therefore needs a new address plan. The linker scripts of both firmwares and `fw/hal/soc_map.h` change with it.

## 3. Target architecture (proposal, needs approval)

### 3.1 Roles

| Core | Mode | Runs |
| --- | --- | --- |
| Secure core | Machine mode | Boot ROM firmware, secure boot, key and Ascon service |
| Main core | Starts in machine mode for a short setup, then drops to user mode | The application firmware verified by the Secure core |

### 3.2 Privilege and PMP in the core (to be confirmed by the core survey C-2)

- Add user mode, `mstatus.MPP`, `mret` returning to the previous mode, and traps for `ecall` from user mode and for a CSR access from user mode.
- Add PMP CSRs as defined in the RISC-V Privileged ISA specification: `pmpcfg0` to `pmpcfg3` at `0x3A0`-`0x3A3` and `pmpaddr0` to `pmpaddr15` at `0x3B0`-`0x3BF`. The number of entries actually built is TBD.
- What the survey must list: the exact CSR bits, instructions and exceptions to add, and the effect on the 5-stage pipeline and on timing. No effort estimate exists yet.

### 3.3 Address plan (proposal, TBD)

Principle: keep the Secure addresses unchanged, move the Normal blocks to windows that are free on the shared bus.

| Block | Address | Size | Access from user mode |
| --- | --- | --- | --- |
| Boot ROM | `0x0000_0000` | 16 KB | No |
| Secure RAM | `0x1000_0000` | 8 KB | No |
| Normal RAM | `0x1001_0000` | 4 KB | Yes |
| IMEM | `0x2000_0000` | 4 KB | Fetch only |
| APB window (SYSCSR, UART0, WDT, PLIC, Mailbox) | `0x4000_0000` | 64 KB | Mailbox only |
| Normal peripherals (UART1, GPIO1, TIMER1) | `0x4001_0000` | 64 KB | Yes |
| SHA-256 | `0x5000_0000` | 64 KB | No |

These addresses are a proposal. The Mailbox is one instance, and whether the Main core reaches it through the same APB window or a second one is open (Q-C2).

### 3.4 Who programs the PMP

The Main core PMP is programmed by the Main core itself in machine mode, in a short setup stage of the firmware that the Secure core has already verified, then locked with the `L` bit before dropping to user mode. The firmware that runs this stage is part of the verified package, so a modified package is rejected before it can run. Whether a bus-level check is needed in addition is open (Q-C3).

## 4. Comparison with the baseline (C-7, to be measured)

| Item | Baseline | Shared bus | Status |
| --- | --- | --- | --- |
| Isolation mechanism | Separate buses, Firewall | Privilege mode and PMP | Proposal |
| Main core path to Secure resources | None | Exists on the bus, blocked by PMP | Proposal |
| Area, power, timing | Measured in `docs/project/` | TBD | Not measured |

Security statement to keep in every comparison: isolation by privilege mode is weaker than physically separate buses. A fault in the PMP logic, a bug in machine-mode code, or a stall caused by one core on the shared bus can affect the other side. Nothing here is a measured result.

## 5. Verification plan

- The existing steps of `make test` stay. A step whose addresses change is rewritten for the new map and the change is listed in the commit message, no step is weakened or skipped.
- New tests: ISA tests for user mode and each PMP case, PMP deny and allow per region, `ecall` and trap return, a taken-over Main core firmware that attacks the Secure addresses (the attack test of the baseline, rewritten for the shared bus).
- Bug-injection on the PMP compare logic to show the tests can fail.

## 6. Open questions

| ID | Question | Decision owner |
| --- | --- | --- |
| Q-C1 | Final address plan (3.3) | Nguyên |
| Q-C2 | Mailbox: one instance with one window or two windows | Nguyên |
| Q-C3 | PMP in the core only, or also a bus-level check | Nguyên, Phát |
| Q-C4 | Number of PMP entries | Phát (after C-2) |
| Q-C5 | Does user mode need `mcycle`-type counters or timer access | Phát |

## 7. Milestones

| Milestone | Content | Plan items |
| --- | --- | --- |
| BC-M0 | This specification approved, repo seeded | C-0, C-1 |
| BC-M1 | Core survey and user mode plus PMP in the core, ISA tests | C-2, C-3 |
| BC-M2 | One-bus SoC, firmware in two modes, attack tests | C-4, C-5, C-6 |
| BC-M3 | Comparison table with measured numbers | C-7 |
