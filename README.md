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
  src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=2500&pause=750&color=F5C542&center=true&vCenter=true&width=920&height=48&lines=I+build+digital+systems+from+architecture+to+silicon.;RISC-V+SoCs+%C2%B7+GPU+%C2%B7+AI+Accelerators+%C2%B7+FPGA;RTL+%E2%86%92+Verification+%E2%86%92+Timing+%E2%86%92+Physical+Design;Turning+architecture+into+measurable+hardware."
  alt="Engineering focus"
/>

<br>

<i>RTL Design · Computer Architecture · FPGA · ASIC · RISC-V · AI Hardware</i>

<br><br>

<sub>
Architecture → RTL → Verification → Timing → Implementation
</sub>

<br><br>

</div>

---

# ◈ LIVE ENGINEERING CONSOLE

<div align="center">

### `PUBLIC BUILD SIGNAL // ACTIVE`

<img
  src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=14&duration=2100&pause=500&color=8B949E&center=true&vCenter=true&width=950&height=40&lines=BUILD+STREAM+%2F%2F+RTL+%C2%B7+FPGA+%C2%B7+ASIC+%C2%B7+RISC-V+%C2%B7+AI+HARDWARE;ACTIVE+SYSTEMS+%2F%2F+GPU+SoC+%C2%B7+AI+ACCELERATOR+%C2%B7+REAL-TIME+RTL;ENGINEERING+LOOP+%2F%2F+DESIGN+%E2%86%92+VERIFY+%E2%86%92+CLOSE+%E2%86%92+MEASURE;CURRENT+MODE+%2F%2F+BUILDING+SYSTEMS+THAT+HAVE+TO+PROVE+THEMSELVES"
  alt="Live engineering stream"
/>

<br>

<img
  width="96%"
  src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=yuvraj-singh-tech&theme=github_dark"
  alt="Yuvraj Singh GitHub engineering activity"
/>

<br>

<table>
<tr>

<td width="50%" align="center">

<img
  width="100%"
  src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=yuvraj-singh-tech&theme=github_dark"
  alt="GitHub engineering statistics"
/>

</td>

<td width="50%" align="center">

<img
  width="100%"
  src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=yuvraj-singh-tech&theme=github_dark&utcOffset=5.5"
  alt="Engineering activity timeline"
/>

</td>

</tr>
</table>

<br>

<img
  width="96%"
  src="https://github-readme-activity-graph.vercel.app/graph?username=yuvraj-singh-tech&bg_color=0D1117&color=8B949E&line=F5C542&point=FFFFFF&area=true&area_color=6B5200&title_color=F5C542&hide_border=true&radius=8&height=260&days=40&custom_title=BUILD%20ACTIVITY%20%2F%2F%20LAST%2040%20DAYS"
  alt="Live GitHub build activity"
/>

<br>

<sub>
COMMITS · REPOSITORIES · ITERATION · BUILD CADENCE
</sub>

<br>

<i>Every graph above is driven by public development activity — not manually entered project metrics.</i>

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

**5 SRAMs**  
<sub>hard macros</sub>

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

- 32 × 32 systolic compute array
- 1,024 processing elements
- INT8 arithmetic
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
<sub>processing elements</sub>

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

*Engineering experience across FPGA systems, microelectronics research and experimental hardware.*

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

### `RESEARCH RECORD // DEVICES → MODELING → PUBLICATION`

*Exploring hardware not only at the architecture level — but down to materials, devices and physical behavior.*

<br>

# 🥇 First-Author Journal Publication

## *Comparative Study of Novel 2D Materials-Based MEMS Piezoresistive Pressure Sensor*

### **Silicon · Springer Nature · 2026**

<br>

<img
  src="https://img.shields.io/badge/FIRST%20AUTHOR-Yuvraj%20Singh-F5C542?style=flat-square"
  height="22">

&nbsp;

<img
  src="https://img.shields.io/badge/FIELD-MEMS%20%2F%20Sensors-8250DF?style=flat-square"
  height="22">

&nbsp;

<img
  src="https://img.shields.io/badge/METHOD-COMSOL%20Multiphysics-1F6FEB?style=flat-square"
  height="22">

&nbsp;

<img
  src="https://img.shields.io/badge/FOCUS-2D%20Materials-238636?style=flat-square"
  height="22">

</div>

<br>

<table>
<tr>

<td width="65%" valign="top">

### ◇ The Research

The work evaluates emerging and conventional piezoresistive materials for **MEMS pressure-sensor design** through structural and electrical multiphysics analysis.

```text
                  MEMS PRESSURE SENSOR
                         │
                         ▼
               PIEZORESISTIVE RESPONSE
                         │
          ┌──────────────┼──────────────┐
          │              │              │
          ▼              ▼              ▼
       BDG            MXene        Silicon Family
                                         │
                                  ┌──────┴──────┐
                                  ▼             ▼
                               SC-Si         Poly-Si
```

The study connects:

**material properties**

↓

**mechanical stress response**

↓

**piezoresistive behaviour**

↓

**device-level sensor performance**

<br>

`MEMS` · `2D Materials` · `Piezoresistivity` · `COMSOL` · `Device Modeling`

</td>

<td width="35%" align="center">

### `PAPER // 2026`

<br>

**FIRST AUTHOR**

<br><br>

**SPRINGER NATURE**

<sub>Silicon</sub>

<br><br>

**4**

<sub>material systems compared</sub>

<br><br>

**0–100 kPa**

<sub>pressure range studied</sub>

<br><br>

**MULTIPHYSICS**

<sub>device-level modeling</sub>

<br><br>

<a href="https://doi.org/10.1007/s12633-026-03699-z">
<img src="https://img.shields.io/badge/READ-THE%20PAPER-F5C542?style=for-the-badge&logo=springer&logoColor=black">
</a>

</td>

</tr>
</table>

<br>

<div align="center">

<sub>PERMANENT PUBLICATION IDENTIFIER</sub>

### [`DOI // 10.1007/s12633-026-03699-z`](https://doi.org/10.1007/s12633-026-03699-z)

</div>

<br>

---

<div align="center">

### `RESEARCH // 02`

## 📄 Nonlinear Memristive Dynamics

### *Modeling of Nonlinear Memristive Dynamics with a Sigmoid Based Window Function*

**ICNARI 2026 · NIT Patna**

</div>

<br>

Research into nonlinear memristive-device behavior using a sigmoid-based window function to model state evolution.

```text
Memristive Device
        │
        ▼
 State Evolution
        │
        ▼
Nonlinear Boundary Behaviour
        │
        ▼
 Sigmoid Window Function
        │
        ▼
 Behavioral Modeling
```

<div align="center">

`Memristors` · `Nonlinear Systems` · `Device Modeling`

</div>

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

# ◈ LIVE CODE MATRIX

<div align="center">

### `PUBLIC REPOSITORY TELEMETRY // LIVE`

*What I build is better represented by the code itself than by a static list of technologies.*

<br>

<table>
<tr>

<td width="50%" align="center">

<img
  width="100%"
  src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=yuvraj-singh-tech&theme=github_dark"
  alt="Languages across public repositories"
/>

<br>

<sub>LANGUAGE FOOTPRINT // PUBLIC REPOSITORIES</sub>

</td>

<td width="50%" align="center">

<img
  width="100%"
  src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=yuvraj-singh-tech&theme=github_dark"
  alt="Languages across GitHub commits"
/>

<br>

<sub>COMMIT FOOTPRINT // DEVELOPMENT ACTIVITY</sub>

</td>

</tr>
</table>

<br>

<img
  src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=13&duration=2300&pause=650&color=F5C542&center=true&vCenter=true&width=920&height=38&lines=SYSTEMVERILOG+%2F%2F+DIGITAL+ARCHITECTURE;PYTHON+%2F%2F+VERIFICATION+%2B+AUTOMATION;C+%2F%2F+BARE-METAL+FIRMWARE;TCL+%2F%2F+IMPLEMENTATION+AUTOMATION;HARDWARE+%2B+SOFTWARE+%2F%2F+ONE+ENGINEERING+STACK"
  alt="Engineering language matrix"
/>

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
  src="https://capsule-render.vercel.app/api?type=transparent&height=90&text=Let's%20Build%20Something%20Worth%20Building.&fontSize=26&fontColor=F5C542&fontAlignY=50"
  width="100%"
  alt="Let's build something worth building"
/>

### *Ambitious ideas. Deep engineering. Real systems.*

<br>

Whether the problem is a datapath, accelerator, RISC-V SoC, FPGA system or silicon implementation —

**I’m always interested in conversations with people building technology that has to work in the real world.**

<br><br>

<a href="https://www.linkedin.com/in/yuvraj-singh-03622a1ab">
<img src="https://img.shields.io/badge/LinkedIn-LET'S%20CONNECT-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white">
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

### `ARCHITECTURE → RTL → VERIFICATION → TIMING → HARDWARE`

<br>

<sub>
Yuvraj Singh · Digital hardware from architecture to implementation.
</sub>

<br><br>

<img
  width="100%"
  src="https://capsule-render.vercel.app/api?type=waving&height=100&section=footer&color=0:F5C542,35:B8860B,70:4B3900,100:0D1117"
/>

</div>
