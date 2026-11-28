<p align="center"><img src="assets/banner.svg" alt="Fatima-Zahrae Idrissi Jaouzi — Digital Hardware Engineering" width="100%"></p>

<h1 align="center">Hi, I'm Fatima-Zahrae</h1>
<p align="center"><strong>Master's Student | Embedded Systems & Robotics</strong><br>Digital Hardware Design · FPGA · ASIC · RTL Verification</p>
<p align="center">
<img src="https://img.shields.io/badge/Focus-FPGA-0284c7?style=for-the-badge" alt="FPGA">
<img src="https://img.shields.io/badge/Focus-ASIC-0f766e?style=for-the-badge" alt="ASIC">
<img src="https://img.shields.io/badge/Verification-UVM-6366f1?style=for-the-badge" alt="UVM">
<img src="https://img.shields.io/badge/Seeking-PFE%202027-d97706?style=for-the-badge" alt="PFE 2027">
</p>

---

## About me

I am a Master's student interested in digital hardware architecture, functional verification and ASIC physical implementation. My projects explore the hardware development flow from RTL design and simulation to FPGA synthesis and ASIC layout.

I am seeking a final-year internship (PFE 2027) in hardware design, FPGA, ASIC or SoC verification.

## Technical skills

| Area | Technologies and tools |
| :--- | :--- |
| Digital design | SystemVerilog, Verilog, RTL, FSM, RISC-V, pipelining |
| Verification | ModelSim, Questa, UVM, SVA, self-checking testbenches, scoreboards, functional coverage |
| FPGA | Quartus Prime, Cyclone V, synthesis, TimeQuest |
| ASIC | Yosys, OpenROAD, OpenSTA, SDC, floorplanning, placement, CTS, routing |
| Design for test | Scan chains, scan patterns, targeted stuck-at fault simulation |
| Embedded systems | STM32 (ARM Cortex-M), STM32CubeIDE, Embedded C, STM32 HAL, FreeRTOS |
| PCB design | KiCad, schematic capture, two-layer PCB, ERC/DRC, Gerber files |
| Interfaces | AXI4-Lite, UART, SPI, I2C, ADC, SWD |
| Development | C, C++, Python, Git, GitHub, VS Code |

---

## Featured projects

### 01 — Five-stage RISC-V RV32I SoC with AXI4-Lite UART

**SystemVerilog · UVM · SVA · ModelSim · Quartus Prime**

- Five-stage pipeline with forwarding and hazard detection, integrated with a memory-mapped UART.
- Standard UVM AXI4-Lite environment with sequences, agent, driver, monitor, scoreboard and coverage.
- Latest documented local run: 40/40 scoreboard checks passed and 100% coverage of the implemented covergroup.
- Successful Cyclone V synthesis: 6,675 ALMs (12%); internal timing analyzed at 50 MHz.

Backpressure verification, external I/O timing closure and physical FPGA-board validation remain incomplete.

[Explore repository](https://github.com/fatimazahraeidrissijaouzi-eng/RISC_V_Project) · [Validation report](https://github.com/fatimazahraeidrissijaouzi-eng/RISC_V_Project/blob/main/docs/VALIDATION_REPORT.md)

### 02 — AES-128 Hardware Accelerator: RTL, DFT & ASIC Physical Design

**SystemVerilog · ModelSim · Yosys · OpenROAD · Nangate45**

- AES-128 encryption RTL, functional testbenches and synthesis.
- Physical implementation through floorplanning, placement, CTS, routing and GDS generation.
- DFT extension with a 388-bit scan chain and targeted stuck-at fault models.
- Reported DFT implementation at 100 MHz: setup slack +1.06 ns, hold slack +0.11 ns.

<p align="center"><img src="https://github.com/fatimazahraeidrissijaouzi-eng/AES_128_ASIC_Project/raw/main/layout/aes_dft_layout.png" alt="AES-128 DFT physical layout" width="65%"></p>

Physical sign-off and exhaustive fault coverage are not established; antenna and capacitance violations remain.

[Explore repository](https://github.com/fatimazahraeidrissijaouzi-eng/AES_128_ASIC_Project) · [Final timing report](https://github.com/fatimazahraeidrissijaouzi-eng/AES_128_ASIC_Project/blob/main/reports/physical_dft/6_finish.rpt)

### 03 — STM32 Data Acquisition Board & Real-Time Embedded System

**STM32F103C8Tx · KiCad · STM32CubeIDE · Embedded C · FreeRTOS**

- Designed a custom two-layer PCB with ADC, UART, I2C, SPI and SWD interfaces.
- Routed the board and generated Gerber and drill fabrication files.
- Developed STM32 HAL firmware with ADC acquisition and communication tasks using FreeRTOS.
- Performed ERC/DRC checks, firmware compilation and separate ADC arithmetic tests.

PCB fabrication, physical hardware testing and embedded runtime validation remain pending.

[Explore repository](https://github.com/fatimazahraeidrissijaouzi-eng/STM32_Data_Acquisition)

---

## Education

- Master's studies in Embedded Systems and Robotics.
- Bachelor's degree in Physical Sciences, Electronics option — Faculty of Sciences Dhar El Mahraz, Fes.

## Areas of interest

- RTL and SoC design
- Functional verification and UVM
- FPGA implementation and timing analysis
- ASIC physical design and design for test

---

<p align="center"><strong>Open to PFE internship opportunities — 2027</strong><br>Explore my repositories for RTL sources, verification environments and implementation reports.</p>
