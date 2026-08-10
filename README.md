<!-- ============================================================
     YUVRAJ SINGH · HARDWARE ENGINEERING PORTFOLIO
     RTL · FPGA · ASIC · RISC-V · AI HARDWARE
============================================================= -->

<div align="center">

<img
  width="100%"
  src="https://capsule-render.vercel.app/api?type=transparent&height=125&text=Yuvraj%20Singh&fontSize=58&fontColor=F5C542&fontAlignY=48&animation=fadeIn"
  alt="Yuvraj Singh"
/>

<img
  src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=2500&pause=700&color=F5C542&center=true&vCenter=true&width=920&height=46&lines=I+build+digital+systems+from+architecture+to+silicon.;RISC-V+SoCs+%C2%B7+GPU+%C2%B7+AI+Accelerators+%C2%B7+FPGA;RTL+%E2%86%92+Verification+%E2%86%92+Timing+%E2%86%92+Physical+Design;Turning+architecture+into+measurable+hardware."
  alt="Engineering focus"
/>

<br>

<i>RTL Design · Computer Architecture · FPGA · ASIC · RISC-V · AI Hardware</i>

<br><br>

<a href="https://www.linkedin.com/in/yuvraj-singh-03622a1ab">
<img height="20" src="https://img.shields.io/badge/LinkedIn-Yuvraj%20Singh-0A66C2?style=flat-square&logo=linkedin&logoColor=white">
</a>
&nbsp;
<a href="mailto:singhyuvraj8637@gmail.com">
<img height="20" src="https://img.shields.io/badge/Email-Connect-EA4335?style=flat-square&logo=gmail&logoColor=white">
</a>
&nbsp;
<a href="https://github.com/yuvraj-singh-tech">
<img height="20" src="https://img.shields.io/badge/GitHub-Hardware%20Portfolio-181717?style=flat-square&logo=github&logoColor=white">
</a>

<br><br>

<sub>
<a href="#-featured-builds">Featured Builds</a>
&nbsp;◆&nbsp;
<a href="#-experience">Experience</a>
&nbsp;◆&nbsp;
<a href="#-research--publications">Research</a>
&nbsp;◆&nbsp;
<a href="#-engineering-stack">Stack</a>
&nbsp;◆&nbsp;
<a href="#-connect">Connect</a>
</sub>

</div>

---

# ◈ LIVE ENGINEERING CONSOLE

<div align="center">

### `PUBLIC BUILD SIGNAL // ACTIVE`

*Code is only interesting when it becomes something that works.*

<br>

<img
  width="96%"
  src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=yuvraj-singh-tech&theme=github_dark"
  alt="Yuvraj Singh GitHub profile activity"
/>

<br>

<table>
<tr>

<td width="50%" align="center">

<img
  width="100%"
  src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=yuvraj-singh-tech&theme=github_dark"
  alt="GitHub statistics"
/>

</td>

<td width="50%" align="center">

<img
  width="100%"
  src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=yuvraj-singh-tech&theme=github_dark&utcOffset=5.5"
  alt="GitHub productive time"
/>

</td>

</tr>
</table>

<br>

<img
  width="96%"
  src="https://github-readme-activity-graph.vercel.app/graph?username=yuvraj-singh-tech&bg_color=0D1117&color=F5C542&line=F5C542&point=FFFFFF&area=true&area_color=7A5C00&title_color=F5C542&hide_border=true&custom_title=Live%20Build%20Activity"
  alt="Live GitHub engineering activity"
/>

<br>

<sub>
Public repositories · commits · active builds · engineering progress
</sub>

</div>

---

# 🎬 Featured Builds

<div align="center">

### `BUILD // 01`

# 🎮 RV-GPSoC

### *RISC-V Graphics Processing SoC*

`RISC-V` · `Programmable GPU` · `SystemVerilog` · `SKY130B` · `RTL → GDSII`

</div>

<table>
<tr>

<td width="67%" valign="top">

### A programmable GPU SoC taken from architecture to physical implementation.

RV-GPSoC integrates a **PicoRV32 RISC-V processor** with a custom raster graphics pipeline, bare-metal firmware, hard SRAM and UART.

```text
PicoRV32
    │
    ▼
Registered SoC Interconnect
    │
    ▼
GPU Command Processor
    │
    ▼
Triangle Setup
    │
    ▼
2 × 2 Quad Rasterizer
    │
    ▼
4-Lane SIMT Shader
    │
    ▼
RGB565 ROP
    │
    ▼
4-Bank SRAM Framebuffer
    │
    ▼
UART Export
```

**Designed and verified:**

- hardware triangle setup
- 2 × 2 quad rasterization
- programmable four-lane SIMT shader
- SRAM-backed RGB565 framebuffer
- memory-mapped GPU commands
- interrupts and completion tags
- bare-metal RISC-V firmware
- CPU → GPU → framebuffer → UART verification

**Physical implementation:**

- SKY130B
- 5 hard SRAM macros
- placement / CTS / routing
- SPEF parasitic extraction
- 9-corner timing analysis
- KLayout full-GDS DRC
- hierarchical SRAM-aware LVS
- final GDSII generation

</td>

<td width="33%" align="center">

<br>

### `ASIC // CLOSED`

<br>

**100 MHz**  
<sub>post-route target</sub>

<br><br>

**1.70 × 1.40 mm**  
<sub>SKY130B die</sub>

<br><br>

**0 / 0**  
<sub>setup / hold violations</sub>

<br><br>

**64 / 64**  
<sub>randomized GPU draws</sub>

<br><br>

**42 / 42**  
<sub>coverage bins</sub>

<br><br>

**0 DRC**  
<sub>KLayout full-GDS</sub>

<br><br>

**UNIQUE MATCH**  
<sub>hierarchical LVS</sub>

<br><br>

<a href="https://github.com/yuvraj-singh-tech/RV-GPSoC">
<img src="https://img.shields.io/badge/EXPLORE-RV--GPSoC-F5C542?style=for-the-badge&logo=github&logoColor=black">
</a>

</td>

</tr>
</table>

<div align="center">

<sub>
SystemVerilog → Firmware → Verification → Synthesis → P&R → STA → DRC / LVS → GDSII
</sub>

</div>

---

<div align="center">

### `BUILD // 02`

# 🧠 NNGA

### *Neural Network GEMM Accelerator*

`INT8` · `32 × 32 Systolic Array` · `CNN → GEMM` · `AXI-Lite` · `FPGA`

</div>

<table>
<tr>

<td width="67%" valign="top">

### A scalable AI compute engine built around GEMM.

NNGA uses a **32 × 32 INT8 systolic array** to accelerate matrix computation for neural-network inference.

Instead of hardwiring one CNN architecture into RTL, software transforms convolution workloads into GEMM operations executed by the reusable hardware engine.

```text
Neural-Network Workload
          │
          ▼
     Quantization
          │
          ▼
      CNN → GEMM
          │
          ▼
  32 × 32 Systolic Array
          │
          ▼
    Accumulation
          │
          ▼
    Requantization
          │
          ▼
   Application Output
```

**Architecture:**

- 1,024 INT8 MAC processing elements
- tiled GEMM execution
- on-chip buffering
- accumulation
- requantization
- AXI-Lite system control

**Hardware/software validation:**

- Python verification
- PyTorch reference models
- CUDA-assisted validation
- CNN-to-GEMM transformation
- hardware-aware inference pipeline
- SceneTune AI application

</td>

<td width="33%" align="center">

<br>

### `AI COMPUTE // FPGA`

<br>

**32 × 32**  
<sub>systolic array</sub>

<br><br>

**1,024**  
<sub>INT8 MAC elements</sub>

<br><br>

**INT8**  
<sub>quantized compute</sub>

<br><br>

**150 MHz**  
<sub>FPGA timing closure</sub>

<br><br>

**AXI-Lite**  
<sub>system control</sub>

<br><br>

**CNN → GEMM**  
<sub>software mapping</sub>

<br><br>

<a href="https://github.com/yuvraj-singh-tech/neural-network-gemm-accelerator">
<img src="https://img.shields.io/badge/EXPLORE-NNGA-F5C542?style=for-the-badge&logo=github&logoColor=black">
</a>

</td>

</tr>
</table>

<div align="center">

<sub>
AI Model → Quantization → GEMM Mapping → Systolic Compute → Application
</sub>

</div>

---

# ⚙️ Hardware Systems

<table>
<tr>

<td width="33%" valign="top">

<div align="center">

### `BUILD // 03`

## ✈️ RT-FSS

**Real-Time FPGA Flight Stabilization**

</div>

```text
MPU6050
   ↓
I²C
   ↓
Pitch Estimation
   ↓
PID
   ↓
PWM
```

Deterministic FPGA sensor-to-actuator control.

**1 kHz feedback loop**

<br>

<a href="https://github.com/yuvraj-singh-tech/flight-stabilization-system">
<b>Explore RT-FSS →</b>
</a>

</td>

<td width="33%" valign="top">

<div align="center">

### `BUILD // 04`

## 🚘 ARBS

**Automotive Reflex Braking System**

</div>

Safety-oriented SystemVerilog architecture with:

- dual supervisors
- voter arbitration
- watchdog
- sensor-fault detection
- fail-silent output
- PWM braking

<br>

<a href="https://github.com/yuvraj-singh-tech/FPGA-Automotive-Reflex-Braking-System">
<b>Explore ARBS →</b>
</a>

</td>

<td width="33%" valign="top">

<div align="center">

### `BUILD // 05`

## 📡 LFGA

**Real-Time FPGA LFM-DDS Generator**

</div>

Programmable waveform-generation architecture:

- DDS
- frequency tuning-word control
- phase accumulator
- sine / cosine LUT
- scenario FSM
- MATLAB analysis

**100 MHz · Xilinx KC705**

<br>

<a href="https://github.com/yuvraj-singh-tech/real-time-fpga-lfm-dds-generator">
<b>Explore LFGA →</b>
</a>

</td>

</tr>
</table>

---

# 🏢 Experience

<div align="center">

### `INDUSTRY // RESEARCH // HARDWARE`

</div>

<br>

## `01 // INDUSTRY`

<table>
<tr>

<td width="27%" valign="top">

### Bharat Electronics Limited

**Bengaluru**

*Hardware / FPGA Engineering*

</td>

<td valign="top">

Worked on a **real-time FPGA LFM-DDS waveform-generation system** using the Xilinx KC705 platform.

The work covered programmable chirp generation, RTL control logic, FPGA implementation, timing closure, MATLAB signal analysis, TCL/Python automation and hardware validation.

<br>

`Verilog` · `FPGA` · `Vivado` · `KC705` · `MATLAB` · `Python` · `TCL`

</td>

</tr>
</table>

<br>

## `02 // RESEARCH`

<table>
<tr>

<td width="27%" valign="top">

### IIT Patna

**Research Internship**

*MEMS / Microelectronics*

</td>

<td valign="top">

Worked on **piezoresistive MEMS pressure-sensor modeling** using COMSOL Multiphysics and emerging 2D materials.

The work developed into my **first-author Springer journal publication**.

<br>

`MEMS` · `COMSOL` · `Sensors` · `2D Materials` · `Multiphysics`

</td>

</tr>
</table>

<br>

## `03 // RESEARCH LAB`

<table>
<tr>

<td width="27%" valign="top">

### NLO+ Laboratory

**Manipal University Jaipur**

*DRDO-funded Research*

</td>

<td valign="top">

Worked on experimental precision-motion hardware and control-system development in a research laboratory environment.

<br>

`Embedded Systems` · `Motion Control` · `Experimental Engineering`

</td>

</tr>
</table>

---

# 📚 Research & Publications

<div align="center">

### `RESEARCH // MICROELECTRONICS`

# 🥇 First-Author Journal Publication

### *Comparative Study of Novel 2D Materials-Based MEMS Piezoresistive Pressure Sensor*

**Silicon · Springer Nature · 2026**

<br>

<img
  src="https://img.shields.io/badge/FIRST%20AUTHOR-Yuvraj%20Singh-F5C542?style=flat-square&logoColor=black"
  height="22">

&nbsp;

<img
  src="https://img.shields.io/badge/DOMAIN-MEMS%20Sensors-8250DF?style=flat-square"
  height="22">

&nbsp;

<img
  src="https://img.shields.io/badge/METHOD-Multiphysics-1F6FEB?style=flat-square"
  height="22">

</div>

<br>

<table>
<tr>

<td width="64%" valign="top">

### Research Focus

The study investigates the behavior of emerging and conventional piezoresistive materials for **MEMS pressure-sensor architectures** through multiphysics modeling.

Four material systems were evaluated:

```text
              PIEZORESISTIVE MATERIAL STUDY
                         │
          ┌──────────────┼──────────────┐
          │              │              │
          ▼              ▼              ▼
 Boron-Doped         MXene         Conventional
   Graphene                           Silicon
                                        │
                              ┌─────────┴─────────┐
                              ▼                   ▼
                       Single-Crystal         Poly-Si
                          Silicon
```

The work combines:

- MEMS sensor architecture
- structural mechanics
- piezoresistive behavior
- emerging 2D materials
- COMSOL Multiphysics simulation
- comparative device analysis

</td>

<td width="36%" align="center">

### `PUBLICATION // 2026`

<br>

**First Author**

<br><br>

**Springer Nature**

<br>

<sub>Silicon</sub>

<br><br>

**MEMS**

<br>

<sub>Piezoresistive Sensors</sub>

<br><br>

**2D Materials**

<br>

<sub>Device Research</sub>

<br><br>

<a href="https://doi.org/10.1007/s12633-026-03699-z">
<img src="https://img.shields.io/badge/READ-THE%20PAPER-F5C542?style=for-the-badge&logo=springer&logoColor=black">
</a>

</td>

</tr>
</table>

<br>

<div align="center">

<sub>DOI</sub>

### [`10.1007/s12633-026-03699-z`](https://doi.org/10.1007/s12633-026-03699-z)

</div>

---

### `RESEARCH // 02`

## 📄 Conference Research

### *Modeling of Nonlinear Memristive Dynamics with a Sigmoid Based Window Function*

**ICNARI 2026 · NIT Patna**

Research focused on modeling **nonlinear memristive-device dynamics** using a sigmoid-based window function.

```text
Memristive Device
       │
       ▼
Nonlinear Dynamics
       │
       ▼
Sigmoid Window Model
       │
       ▼
Behavioral Analysis
```

`Memristors` · `Nonlinear Modeling` · `Device Dynamics`

---

# 🛠️ Engineering Stack

<div align="center">

### `RTL // ARCHITECTURE`

<img height="22" src="https://img.shields.io/badge/SystemVerilog-RTL-6C4AB6?style=flat-square">
<img height="22" src="https://img.shields.io/badge/Verilog-HDL-00599C?style=flat-square">
<img height="22" src="https://img.shields.io/badge/RISC--V-SoC-283272?style=flat-square&logo=riscv&logoColor=white">
<img height="22" src="https://img.shields.io/badge/AXI--Lite-Interface-007ACC?style=flat-square">
<img height="22" src="https://img.shields.io/badge/INT8-AI%20Compute-238636?style=flat-square">

<br><br>

### `FPGA // ASIC`

<img height="22" src="https://img.shields.io/badge/Xilinx-Vivado-E01F27?style=flat-square">
<img height="22" src="https://img.shields.io/badge/Yosys-Synthesis-D29922?style=flat-square">
<img height="22" src="https://img.shields.io/badge/OpenLane-ASIC-1F6FEB?style=flat-square">
<img height="22" src="https://img.shields.io/badge/OpenROAD-P%26R-238636?style=flat-square">
<img height="22" src="https://img.shields.io/badge/OpenSTA-STA-F0883E?style=flat-square">
<img height="22" src="https://img.shields.io/badge/SKY130B-PDK-8250DF?style=flat-square">
<img height="22" src="https://img.shields.io/badge/KLayout-DRC-0969DA?style=flat-square">
<img height="22" src="https://img.shields.io/badge/Netgen-LVS-A371F7?style=flat-square">

<br><br>

### `VERIFICATION // SOFTWARE`

<img height="22" src="https://img.shields.io/badge/Python-Automation-3776AB?style=flat-square&logo=python&logoColor=white">
<img height="22" src="https://img.shields.io/badge/C-Bare--Metal-A8B9CC?style=flat-square&logo=c&logoColor=black">
<img height="22" src="https://img.shields.io/badge/cocotb-Verification-58A6FF?style=flat-square">
<img height="22" src="https://img.shields.io/badge/Verilator-Simulation-238636?style=flat-square">
<img height="22" src="https://img.shields.io/badge/PyTorch-AI-EE4C2C?style=flat-square&logo=pytorch&logoColor=white">
<img height="22" src="https://img.shields.io/badge/MATLAB-Analysis-E16737?style=flat-square">

</div>

---

# 🧭 Portfolio Architecture

```text
                              YUVRAJ SINGH
                                   │
          ┌────────────────────────┼────────────────────────┐
          │                        │                        │
          ▼                        ▼                        ▼
    COMPUTE SYSTEMS          REAL-TIME RTL           SILICON / DEVICES
          │                        │                        │
     ┌────┴────┐              ┌────┴────┐              ┌────┴────┐
     │         │              │         │              │         │
     ▼         ▼              ▼         ▼              ▼         ▼
 RV-GPSoC    NNGA           RT-FSS     ARBS          ASIC PD    MEMS
 RISC-V      INT8           Flight   Automotive      SKY130B   Sensors
   GPU       NPU            Control     Safety
     │         │              │          │
     └────┬────┘              └────┬─────┘
          │                        │
          ▼                        ▼
 COMPUTER ARCHITECTURE       DETERMINISTIC SYSTEMS
```

---

# ✦ Engineering Philosophy

<div align="center">

### *An idea becomes interesting when it has to survive reality.*

</div>

I like systems that eventually have to prove themselves as something measurable:

```text
a clean waveform
a passing scoreboard
a deterministic control loop
a closed timing report
a matched LVS netlist
a routed physical design
a working hardware system
```

I want to understand technology deeply enough to know:

**why it works · where it breaks · what limits it · how to improve it**

And then build the next version better.

---

# 🤝 Connect

<div align="center">

<br>

<img
  src="https://capsule-render.vercel.app/api?type=transparent&height=85&text=Let's%20Build%20Something%20Worth%20Building.&fontSize=25&fontColor=F5C542&fontAlignY=50"
  width="100%"
  alt="Let's build something worth building"
/>

### *Engineering gets interesting when ambitious ideas become real systems.*

<br>

<sub>
RTL · Computer Architecture · FPGA · ASIC · RISC-V · AI Hardware
</sub>

<br><br>

<a href="https://www.linkedin.com/in/yuvraj-singh-03622a1ab">
<img src="https://img.shields.io/badge/LinkedIn-CONNECT-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white">
</a>

&nbsp;

<a href="mailto:singhyuvraj8637@gmail.com">
<img src="https://img.shields.io/badge/Email-REACH%20OUT-EA4335?style=for-the-badge&logo=gmail&logoColor=white">
</a>

&nbsp;

<a href="https://github.com/yuvraj-singh-tech">
<img src="https://img.shields.io/badge/GitHub-EXPLORE%20THE%20BUILDS-181717?style=for-the-badge&logo=github&logoColor=white">
</a>

<br><br><br>

### `Architecture → RTL → Verification → Timing → Hardware`

<br>

<sub>
© 2026 Yuvraj Singh · Digital hardware from architecture to implementation.
</sub>

<br><br>

<img
  width="100%"
  src="https://capsule-render.vercel.app/api?type=waving&height=90&section=footer&color=0:F5C542,45:B8860B,100:0D1117"
/>

</div>
