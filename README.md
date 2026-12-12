<h1 align="center">AVINASH KOLLU</h1>

<p align="center">
  <b>Founder, <a href="https://www.rivoryxatechnologies.com">Rivoryxa Technologies</a></b> &nbsp;|&nbsp; RTL and FPGA verification
</p>

<p align="center">
  Digital design and silicon implementation. I build synthesizable RTL in Verilog,
  verify it with UVM and formal property proofs, and read the waveforms.
</p>

<p align="center">
  <a href="mailto:aviinash.kollu@gmail.com"><img src="https://img.shields.io/badge/Email-aviinash.kollu%40gmail.com-red?style=flat-square&logo=gmail&logoColor=white"></a>
  <a href="https://github.com/search?q=author%3Aavinashkollu-git+is%3Apr+is%3Amerged&type=pullrequests"><img src="https://img.shields.io/badge/Merged%20PRs-live%20list-1f6feb?style=flat-square&logo=github&logoColor=white"></a>
  <img src="https://img.shields.io/badge/Focus-RTL%20%7C%20VLSI%20%7C%20Computer%20Architecture-1f6feb?style=flat-square">
</p>

---

### Selected results

| Organisation | Work | Result |
|---|---|---|
| **Microsoft** | CHERIoT Ibex core: wrong limit in a range check | [Merged](https://github.com/microsoft/cheriot-ibex/pull/106) by a Microsoft engineer |
| **CEA, France** | CV32E40P: do two FPU fixes hold when pipelined? | Yes, in every run: [public report](https://github.com/Rivoryxa-Technologies/core-v-investigation-reports/blob/main/cv32e40p-trl5/02-issue-1060-pipelined-fpu.md) |
| **ETH Zurich and Bologna** | PULP AXI bus library: width converter | 2 write-response bugs found with formal checks |
| **UC Berkeley** | Saturn vector unit: wrong float rounding | [Merged](https://github.com/ucb-bar/saturn-vectors/pull/117) |
| **CHIPS Alliance** | VeeR EL2 core: trap reported the wrong instruction | [Merged](https://github.com/chipsalliance/Cores-VeeR-EL2/pull/651) |
| **OpenHW Foundation** | CV32E40P core: 15 coverage holes, open two years | All 15 answered: [report](https://github.com/Rivoryxa-Technologies/core-v-investigation-reports/blob/main/cv32e40p-trl5/03-coverage-holes-trl5-scope.md); 3 PRs merged (below) |
| **Verilator** | Simulator: some assertions could never fail | [Merged](https://github.com/verilator/verilator/pull/9382) |

Every merged pull request, kept up to date by GitHub: [live list](https://github.com/search?q=author%3Aavinashkollu-git+is%3Apr+is%3Amerged&type=pullrequests).

---

### What I work on

- **RTL design** in Verilog: pipelines, FSMs, arbiters, serial interfaces
- **Computer architecture**: RISC-V, pipelining, forwarding, hazards, memory
- **Verification**: UVM (driver, monitor, scoreboard, golden reference model), formal property verification (assertions, cover, bounded model checking &amp; temporal induction), constrained-random &amp; self-checking testbenches
- **CDC**: gray-code pointers, multi-flop synchronizers, async FIFOs

I work with a fully open-source hardware flow: **Icarus Verilog** and **Verilator**
for simulation, the **Accellera UVM** library for constrained-random verification,
**Yosys + SymbiYosys (yosys-smtbmc, z3)** for synthesis checks and formal proofs, and **GTKWave**
for waveforms. Every project *simulates*, *synthesizes*, and where it matters, is
*formally proven*.

---

### Featured Hardware Projects

| Project | What it is | Highlights |
|---|---|---|
| **[rv32-emu-verif](https://github.com/avinashkollu-git/rv32-emu-verif)** | Emulation-style verification of an RV32I 5-stage core | UVM on Verilator, C reference model via DPI-C, synthesizable transactors and checkers, SVA, Python regression with failure triage |
| **[can-controller-rtl](https://github.com/avinashkollu-git/can-controller-rtl)** | CAN 2.0A controller (SystemVerilog, APB) | UVM testbench on Verilator, SVA, C driver co-simulation, SKY130 synthesis |
| **[amba-uvm-vip](https://github.com/avinashkollu-git/amba-uvm-vip)** | APB3 and AXI4-Lite slaves with UVM agents | SVA protocol checkers, functional coverage, bug-injection regression |
| **[rv32-synth-sta](https://github.com/avinashkollu-git/rv32-synth-sta)** | Synthesis and static timing of an RV32I core on SKY130 | Yosys + OpenSTA, +25% Fmax from three RTL timing fixes, pipelined multiplier, clock gating, gate-level sim |
| **[rv32-uarch-perf](https://github.com/avinashkollu-git/rv32-uarch-perf)** | RV32I core with I-cache, 2-bit predictor + BTB, performance counters | C++ performance model within 2.2% of RTL IPC, Perl reporting |

### Earlier Building Blocks

| Project | What it is | Highlights |
|---|---|---|
| **[riscv-5stage-core](https://github.com/avinashkollu-git/riscv-5stage-core)** | 32-bit RV32I 5-stage pipelined CPU | Data forwarding, load-use stall, branch flush, bundled Python assembler, all tests pass |
| **[async-fifo](https://github.com/avinashkollu-git/async-fifo)** | Sync + async (CDC) FIFO | Gray-code pointers, 2-flop synchronizers, registered flags, 167/63 MHz verified |
| **[spi-master](https://github.com/avinashkollu-git/spi-master)** | Configurable SPI master | All four modes (CPOL/CPHA), programmable clock divider, full-duplex, verified both directions |
| **[uart-controller](https://github.com/avinashkollu-git/uart-controller)** | Parameterized 8N1 UART | Configurable baud, mid-bit sampling, input synchronizer, loopback tested |
| **[uvm-fifo-verification](https://github.com/avinashkollu-git/uvm-fifo-verification)** | UVM + formal verification of a sync FIFO | Layered UVM env (driver, monitor, scoreboard, golden-queue model) passing on Verilator + Accellera UVM (1326 checks, 0 errors); FIFO invariants formally proven (temporal induction) with Yosys + z3 |

Each repo ships **RTL + self-checking testbench + waveform + README**, and runs with a
one-line `make test`.

---

### Systems &amp; Performance

| Project | What it is | Highlights |
|---|---|---|
| **[High-Performance-LLM-Systems](https://github.com/avinashkollu-git/High-Performance-LLM-Systems)** | Llama-3 inference on Apple M4 silicon | Roofline model of the memory-bandwidth ceiling, MLX benchmark harness (TTFT / decode tok/s / peak memory), quantization trade-offs |

The same reasoning silicon uses (arithmetic intensity, the memory wall, roofline
analysis), applied to real inference on Apple Silicon.

---

### Open Source

Contributions across respected RISC-V organizations, spanning RTL, hardware documentation, verification tooling, and architectural certification:

- **[OpenHW CV32E40P (RISC-V core)](https://github.com/openhwfoundation/cv32e40p/pull/1072)** (merged): fixed the controller formal bind, which connected the assertions to clock and reset signals that do not exist in the controller, so the controller assertions had no working clock.
- **[OpenHW CV32E40P formal assertion](https://github.com/openhwfoundation/cv32e40p/pull/1073)** (open): an SVA property for an unreachable controller state (issue #1010), proven with Yosys + SymbiYosys, checked non-vacuous with cover checks, and shown to catch an injected RTL bug.
- **[OpenHW CVE2 (RISC-V core)](https://github.com/openhwgroup/cve2/pull/334)** (merged): a maintainer-approved fix for IEEE 1800 `$fatal` standards compliance in OpenHW's CVE2 RISC-V core, re-verified by the maintainer on Verilator and Questa. Official **OpenHW Foundation Contributor**.
- **[OpenHW core-v-mcu](https://github.com/openhwgroup/core-v-mcu/pull/371)** (merged): documented how the APB Timer implements the RISC-V machine timer (`mtime` / `mtimecmp`, MTIME), including the register mapping and a firmware programming sequence, and, on maintainer review, added the standard safe three-step `mtimecmp` update to avoid a spurious machine timer interrupt. Grounded in the RTL.
- **[CHIPS Alliance riscv-dv](https://github.com/chipsalliance/riscv-dv/pull/1035)** (open, in review): a Python fix so the CSR test generator reads read-only CSRs instead of emitting illegal writes that hang the test, motivated by lowRISC/ibex#1337.
- **[RISC-V ACT4 on CORE-V Wally](https://github.com/riscv/riscv-arch-test)** (OpenHW, in progress): bringing up RISC-V International's Architectural Certification Tests (ACT4) on the CORE-V Wally core; generated self-checking test ELFs from the Sail reference model, built the Verilator model, and ran the rv32imc suite to 95/95 pass (rv64gc 1969/1976). Also ran ACT4 on CV32E40P (94/94) and built its run flow.

---

### Toolbox

<p>
  <img src="https://img.shields.io/badge/Verilog-HDL-orange?style=flat-square">
  <img src="https://img.shields.io/badge/SystemVerilog-HDL-orange?style=flat-square">
  <img src="https://img.shields.io/badge/UVM-verification-e11d48?style=flat-square">
  <img src="https://img.shields.io/badge/Formal-SVA%20%7C%20SymbiYosys-8b5cf6?style=flat-square">
  <img src="https://img.shields.io/badge/RISC--V-RV32I-283272?style=flat-square&logo=riscv&logoColor=white">
  <img src="https://img.shields.io/badge/Verilator-sim-3fb950?style=flat-square">
  <img src="https://img.shields.io/badge/Icarus%20Verilog-sim-3fb950?style=flat-square">
  <img src="https://img.shields.io/badge/GTKWave-waveforms-58a6ff?style=flat-square">
  <img src="https://img.shields.io/badge/Yosys-synthesis-yellow?style=flat-square">
  <img src="https://img.shields.io/badge/C-language-00599C?style=flat-square&logo=c&logoColor=white">
  <img src="https://img.shields.io/badge/Python-language-3776AB?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/MLX-Apple%20Silicon-black?style=flat-square&logo=apple">
  <img src="https://img.shields.io/badge/MATLAB-signals-EE7422?style=flat-square">
  <img src="https://img.shields.io/badge/Git-vcs-F05032?style=flat-square&logo=git&logoColor=white">
</p>

---

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=avinashkollu-git&show_icons=true&hide_border=true&theme=github_dark" height="150">
</p>

<p align="center"><i>Founder of <a href="https://www.rivoryxatechnologies.com">Rivoryxa Technologies</a>: pilot verification work for RTL and FPGA teams.</i></p>
