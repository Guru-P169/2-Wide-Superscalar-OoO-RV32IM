# 2-Wide Superscalar Out-of-Order RV32IM Processor

A **2-wide superscalar, out-of-order RISC-V (RV32IM)** processor written in SystemVerilog, with a full memory hierarchy (L1 I-cache, L1 D-cache, shared L2) and an **AXI4 master** interface. The design was simulated with a branch/memory-heavy benchmark and taken through an **RTL → GDSII** flow (SAED32 32 nm).

| Metric | Value |
|---|---|
| ISA | RV32IM (32-bit integer base + multiply/divide) |
| Issue width | 2-wide fetch / decode / rename / dispatch / commit |
| Execution | Out-of-order issue and execute, in-order commit |
| Benchmark IPC | **1.55** |
| Target clock | **75 MHz** |
| Std cells | 147,081 |
| Area | 475,346.87 µm² |
| Technology | SAED32 32 nm, 1P9M |
| External interface | AXI4 master |

---

## Architecture

![2-Wide Superscalar OoO RV32IM Architecture](Architecture/rv32im_architecture.jpg)

The core is split into the following blocks:

| Block | Description |
|---|---|
| **Front-End** | PC generation, gshare branch predictor, BTB, return address stack (RAS) and a fetch queue that feeds two instructions per cycle |
| **Decode & Rename** | Dual decode, register renaming with RAT, free list and rename checkpoints for fast branch recovery |
| **Dispatch & Issue** | Allocates ROB entries and routes micro-ops into an integer issue queue and a memory issue queue; wakeup/select logic |
| **Execution** | 2 × ALU, 2 × branch unit and a shared multiplier/divider |
| **Writeback / Completion** | Completion bus broadcasts results to the PRF, issue queues and ROB |
| **Commit** | In-order retirement from the ROB, architectural state update, CSR unit |
| **Recovery** | Branch misprediction recovery and exception handling |
| **LSQ** | Load queue, store queue, store-to-load forwarding and memory-order checker |
| **Memory subsystem** | L1 I-cache, L1 D-cache, shared L2 cache and AXI4 bridge to external memory |

### Key microarchitecture parameters

Taken from the default parameters of the leaf modules in `rtl/`:

| Structure | Size |
|---|---|
| Architectural registers | 32 |
| Physical registers (PRF) | 64 |
| Reorder buffer | 32 entries |
| Integer issue queue | 8 entries |
| Memory issue queue | 8 entries |
| Load queue / store queue | 16 entries each |
| Fetch queue | 8 entries |
| Rename checkpoints | up to 8 |
| Return address stack | 8 entries |
| Global history register | 4 bits |

> Cache sizes and predictor table sizes depend on how the leaf modules are instantiated; check the parameters in `rtl/soc/rv32im_memory_subsystem_g.sv` and `rtl/frontend/` before quoting capacities.

---

## Repository Structure

```
.
├── Architecture/
│   └── rv32im_architecture.jpg        # Block diagram
├── physical_design/
│   └── gds2.jpg                       # IC Compiler II layout view
├── results/
│   ├── benchmark_result.png           # Summary card (IPC, cache hit rates, area)
│   └── console.png                    # Full simulation console output
├── rtl/
│   ├── top/         rv32im_ooo_superscalar.sv     # Top level (core + memory subsystem + AXI4)
│   ├── soc/         Core integration and memory subsystem
│   ├── frontend/    PC, fetch, fetch queue, gshare BHT, BTB, RAS, branch predictor
│   ├── decode/      Instruction fields, decoder, immediate generator, decode stage
│   ├── rename/      RAT, free list, PRF, rename checkpoints
│   ├── dispatch/    Dispatch logic
│   ├── issue/       Integer / memory issue queues, wakeup and select
│   ├── execute/     ALU, branch unit, MUL/DIV, LSU, operand bypass, exec arbiter
│   ├── writeback/   Writeback and completion bus
│   ├── commit/      ROB, commit stage, architectural state, CSR
│   ├── recovery/    Branch recovery, exception and recovery controllers
│   ├── memory/
│   │   ├── l1_icache/   L1 instruction cache
│   │   ├── l1_dcache/   L1 data cache
│   │   ├── l2_cache/    L2 cache, controller and I/D arbiter
│   │   └── lsq/         Load queue, store queue, forwarding, ordering checker
│   ├── axi4/        AXI4 master, read/write engines, ID tracker, protocol checker
│   └── blocks/      Grouped sub-blocks used by the core integration
├── LICENSE
└── README.md
```

### Main RTL modules

| Module | Role |
|---|---|
| `rv32im_ooo_superscalar.sv` | Top level: OoO core + memory subsystem with AXI4 master port |
| `rv32im_ooo_core_g.sv` | Core integration (front-end → rename → issue → execute → commit) |
| `rv32im_branch_predictor_g.sv` | gshare + BTB + RAS prediction for two fetch slots |
| `rv32im_fetch_queue_g.sv` | Decouples fetch from dual dispatch |
| `rv32im_rename_g.sv` / `rv32im_rat_g.sv` | Register renaming and mapping table |
| `rv32im_rename_checkpoint_g.sv` | Checkpointing of rename state for branch recovery |
| `rv32im_int_issue_queue_g.sv` | Integer reservation/issue queue with wakeup |
| `rv32im_mem_issue_queue_g.sv` | Memory operation issue queue |
| `rv32im_muldiv_unit_g.sv` | Shared multiply/divide unit (RV32M) |
| `rv32im_rob_g.sv` | Reorder buffer, 2-wide allocation and commit |
| `rv32im_lsq_g.sv` | Load/store queue with store-to-load forwarding |
| `rv32im_l1_icache_g.sv` / `rv32im_l1_dcache_g.sv` | L1 caches |
| `rv32im_l2_cache_g.sv` | Shared L2 cache |
| `rv32im_axi4_master_g.sv` | AXI4 master interface to external memory |
| `rv32im_axi4_protocol_checker_g.sv` | Runtime AXI4 protocol checking |

---

## Benchmark Results

Simulated in Vivado; results below come from the benchmark console output.

![Benchmark summary](results/benchmark_result.png)

| Item | Value |
|---|---|
| Static instructions | 347 |
| Retired instructions | 264,991 |
| Total cycles | 170,583 |
| **IPC** | **1.55** |
| Loads / stores | 800 / 1 |
| MUL/DIV issued | 457 |
| Register/status checks | 32 pass, 0 fail |

### Branch prediction

| Type | Resolved | Mispredicted |
|---|---|---|
| Conditional branches | 33,053 | 156 (≈ 99.5 % correct) |
| JAL | 28,006 | 37 |
| JALR | 4,000 | 0 |

RAS push / pop: 4,002 / 4,004.

### Cache performance

| Cache | Lookups | Hits | Misses | Hit rate |
|---|---|---|---|---|
| L1 Instruction | 165,957 | 165,783 | 174 | **99.89 %** |
| L1 Data | 905 | 894 | 11 | **98.78 %** |
| Shared L2 | 359 | 312 | 47 | **86.90 %** |

Main memory traffic: 368 reads and 1 write (369 transactions).

![Simulation console](results/console.png)

---

## Physical Design

The design was taken through placement and routing in **Synopsys IC Compiler II** using the **SAED32 32 nm** library (1P9M).

| Item | Value |
|---|---|
| Standard cells | 147,081 |
| Cell area | 475,346.87 µm² |
| Target clock | 75 MHz |
| Status | Physical signoff ongoing |

![GDSII layout](physical_design/gds2.jpg)

*Left: full-chip layout in IC Compiler II. Right: zoomed view of a small region showing standard cells and metal routing.*

---

## Simulation

The benchmark prints a console report with IPC, branch statistics, cache hit rates, memory transactions and register checks (see `results/console.png`).

The top module is `rv32im_ooo_superscalar`. It exposes a standard AXI4 master port (`m_axi_*`) with 32-bit address/data and 4-bit IDs, which the testbench connects to a memory model.

---

## License

Released under the [Apache License 2.0](LICENSE).

## Author

**Guru P**, [@Guru-P169](https://github.com/Guru-P169)

Related project: [RV32I Cache Memory Hierarchy](https://github.com/Guru-P169/rv32i-cache-memory-hierarchy)
