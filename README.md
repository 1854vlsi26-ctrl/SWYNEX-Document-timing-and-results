# Task 04: Document Timing and Results - Simulated Digital Controller

## 1. Project Overview
This final project phase documents the post-implementation timing analysis, FPGA resource utilization, power estimation, and end-to-end verification results for the `digital_controller` design.

## 2. Tools & Target Hardware
* **Synthesis, Implementation & STA Tool:** Xilinx Vivado 2018.3
* **Target FPGA Device:** Xilinx Spartan-7 (`xc7s50csga324-1`)
* **Target Clock Frequency:** 100 MHz (`10.000 ns` clock period, 50% duty cycle)
* **Documentation & Version Control:** Markdown & GitHub

## 3. Timing Constraints & Static Timing Analysis (STA) Results
A primary clock constraint (`sys_clk`, 10 ns period) was applied via `timing_constraints.xdc` to run post-implementation Static Timing Analysis (STA):

| Timing Metric | Value | Status / Interpretation |
| :--- | :---: | :--- |
| **Target Clock Period** | `10.000 ns` (100 MHz) | Primary system clock (`sys_clk`) |
| **Worst Pulse Width Slack (WPWS)** | **`4.500 ns`** | **MET** (0 failing endpoints) |
| **Total Pulse Width Negative Slack (TPWS)** | **`0.000 ns`** | **MET** (Clean clock tree distribution) |
| **Setup Slack (WNS)** | `NA` | Single-stage output register (no internal reg-to-reg paths) |
| **Hold Slack (WHS)** | `NA` | Single-stage output register (no external I/O delay constraints) |
| **Failing Timing Endpoints** | **`0`** | All user-specified timing constraints met |

### Engineering Decisions & Timing Explanation
* **Why WNS/WHS show `NA`:** The `digital_controller` architecture registers the combinational logic directly into a single output flip-flop (`out_reg`) without internal sequential feedback paths or external `set_input_delay` / `set_output_delay` constraints. Consequently, Vivado evaluates pulse width timing (`WPWS = 4.500 ns`), confirming the clock network operates reliably at 100 MHz without minimum pulse width violations.

## 4. FPGA Resource Utilization & Power Summary
* **Slice LUTs:** 2 used out of 32,600 (`< 0.01%`) — mapped as two `LUT2` primitives.
* **Slice Registers (Flip-Flops):** 1 used out of 65,200 (`< 0.01%`) — mapped as one `FDRE` synchronous register.
* **Bonded IOBs:** 6 used out of 210 (`2.86%`) — 5 inputs (`clk`, `reset`, `enable`, `input_a`, `input_b`) and 1 output (`out`).
* **Global Clock Buffers (`BUFG`):** 1 used out of 32 (`3.13%`).
* **Total On-Chip Power:** `0.071 W` (71 mW estimated post-implementation).

## 5. End-to-End Project Summary (Tasks 01–04)
1. **Task 01 (Logic Specification):** Derived Boolean equation ($\text{out} = \overline{\text{reset}} \cdot \text{enable} \cdot \text{input\_a} \cdot \text{input\_b}$) and verified 16 truth table states.
2. **Task 02 (RTL Design):** Implemented synthesizable synchronous Verilog (`digital_controller.v`).
3. **Task 03 (Functional Verification):** Executed self-checking testbench (`tb_digital_controller.v`), achieving `16 / 16 PASS` at 100 MHz.
4. **Task 04 (Timing & Implementation):** Completed Synthesis, Place & Route, Bitstream generation, and Static Timing Analysis with zero timing violations.

## 6. Limitations
* **Virtual I/O Pin Assignment:** Physical board pin locations (`PACKAGE_PIN`) and board-level trace delays (`set_input_delay` / `set_output_delay`) were waived (`Warning` severity) since the project targets a simulated digital controller rather than a specific physical evaluation board.
