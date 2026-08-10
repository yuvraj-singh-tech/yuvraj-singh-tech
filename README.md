<!-- ============================================================
     YUVRAJ SINGH · GITHUB PROFILE
     RTL · FPGA · ASIC · RISC-V · AI HARDWARE
============================================================= -->

<div align="center">

<img
  width="100%"
  src="https://capsule-render.vercel.app/api?type=transparent&height=130&text=Yuvraj%20Singh&fontSize=58&fontColor=F5C542&fontAlignY=48&animation=fadeIn"
  alt="Yuvraj Singh"
/>

<img
  src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=2600&pause=750&color=F5C542&center=true&vCenter=true&width=900&height=45&lines=I+build+digital+systems+from+architecture+to+silicon.;RTL+%E2%86%92+Verification+%E2%86%92+Timing+%E2%86%92+Physical+Design;RISC-V+SoCs+%C2%B7+GPU+%C2%B7+AI+Accelerators+%C2%B7+FPGA;Turning+architecture+into+measurable+hardware."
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

### *Building. Verifying. Closing timing. Shipping the next system.*

<img
  width="96%"
  src="https://github-readme-activity-graph.vercel.app/graph?username=yuvraj-singh-tech&bg_color=0D1117&color=F5C542&line=F5C542&point=FFFFFF&area=true&area_color=7A5C00&title_color=F5C542&hide_border=true&custom_title=Yuvraj%20Singh%20%7C%20Live%20Build%20Activity"
  alt="Live GitHub engineering activity"
/>

<table>
<tr>

<td width="52%" align="center">

<img
  width="100%"
  src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=yuvraj-singh-tech&theme=github_dark"
  alt="GitHub engineering profile"
/>

</td>

<td width="48%" align="center">

<img
  width="100%"
  src="https://streak-stats.demolab.com?user=yuvraj-singh-tech&hide_border=true&background=0D1117&ring=F5C542&fire=FFB000&currStreakLabel=F5C542&sideLabels=C9D1D9&currStreakNum=FFFFFF&sideNums=FFFFFF&dates=8B949E"
  alt="GitHub contribution streak"
/>

</td>

</tr>
</table>

<sub>
Live panels update from public GitHub activity.
</sub>

</div>

---

## ⚡ Engineering Snapshot

<table>
<tr>

<td align="center" width="20%">
<h3>100 MHz</h3>
<sub>RISC-V GPU ASIC<br>post-route closure</sub>
</td>

<td align="center" width="20%">
<h3>32 × 32</h3>
<sub>INT8 systolic<br>AI accelerator</sub>
</td>

<td align="center" width="20%">
<h3>1,024</h3>
<sub>parallel INT8<br>MAC elements</sub>
</td>

<td align="center" width="20%">
<h3>150 MHz</h3>
<sub>NNGA FPGA<br>timing closure</sub>
</td>

<td align="center" width="20%">
<h3>1 kHz</h3>
<sub>deterministic FPGA<br>control loop</sub>
</td>

</tr>
</table>

<table>
<tr>

<td align="center" width="25%">
<b>RTL → GDSII</b><br>
<sub>SKY130B implementation</sub>
</td>

<td align="center" width="25%">
<b>5 Hard SRAMs</b><br>
<sub>macro-integrated SoC</sub>
</td>

<td align="center" width="25%">
<b>First Author</b><br>
<sub>Springer Silicon</sub>
</td>

<td align="center" width="25%">
<b>BEL Bengaluru</b><br>
<sub>FPGA engineering</sub>
</td>

</tr>
</table>

---

# ◇ BUILDING HARDWARE, END TO END

I’m an **Electronics & Communication Engineering graduate** focused on digital hardware and computer architecture.

I’m most interested in systems where the work does not stop after writing RTL.

I like carrying an idea through the entire engineering path:

```text
                  IDEA
                    │
                    ▼
              ARCHITECTURE
                    │
                    ▼
                   RTL
                    │
                    ▼
              VERIFICATION
                    │
                    ▼
          FIRMWARE / SOFTWARE
                    │
                    ▼
           SYNTHESIS + TIMING
                    │
                    ▼
          FPGA / PHYSICAL DESIGN
                    │
                    ▼
            MEASURED HARDWARE
```

My work spans **RISC-V SoCs, programmable graphics, neural-network accelerators, real-time FPGA systems, digital control and microelectronics research**.

What fascinates me most is the boundary where an architectural idea becomes physical reality:

> **datapaths · memory movement · latency · timing paths · compute efficiency · silicon**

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

### A programmable GPU SoC taken all the way to physical implementation.

RV-GPSoC integrates a **PicoRV32 RISC-V processor** with a custom raster graphics pipeline, firmware, hard SRAM and UART.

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
- programmable four-lane shader
- SRAM-backed framebuffer
- memory-mapped GPU commands
- interrupts and completion tags
- bare-metal RISC-V firmware
- CPU → GPU → framebuffer → UART end-to-end verification

**Physical implementation:**

- SKY130B
- 5 hard SRAM macros
- placement / CTS / routing
- SPEF extraction
- 9-corner timing analysis
- KLayout full-GDS DRC
- hierarchical SRAM-aware LVS
- final GDSII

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

Instead of hardwiring one CNN architecture into RTL, software transforms convolution workloads into GEMM operations that can be executed by the reusable hardware engine.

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
- FTW control
- phase accumulator
- sine / cosine LUT
- scenario FSM
- MATLAB analysis

**100 MHz · KC705**

<br>

<a href="https://github.com/yuvraj-singh-tech/real-time-fpga-lfm-dds-generator">
<b>Explore LFGA →</b>
</a>

</td>

</tr>
</table>

---

# 🏢 Experience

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

The research developed into my **first-author Springer journal publication**.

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

### `FIRST AUTHOR // JOURNAL`

## *Comparative Study of Novel 2D Materials-Based MEMS Piezoresistive Pressure Sensor*

### Silicon · Springer Nature · 2026

</div>

The work compares the piezoresistive response of:

```text
Boron-Doped Graphene
        │
       MXene
        │
Single-Crystal Silicon
        │
    Poly-Silicon
```

for MEMS pressure sensing using multiphysics modeling.

<div align="center">

<a href="https://doi.org/10.1007/s12633-026-03699-z">
<img src="https://img.shields.io/badge/SPRINGER-READ%20THE%20PAPER-F5C542?style=for-the-badge&logo=springer&logoColor=black">
</a>

<br><br>

<sub>DOI · 10.1007/s12633-026-03699-z</sub>

</div>

<br>

### 📄 Conference Research

**Modeling of Nonlinear Memristive Dynamics with a Sigmoid Based Window Function**

*ICNARI 2026 · NIT Patna*

Research on nonlinear memristive-device behavior using a sigmoid-based window function.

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
  src="https://capsule-render.vercel.app/api?type=transparent&height=80&text=Let's%20Build%20Something%20Worth%20Building.&fontSize=25&fontColor=F5C542&fontAlignY=50"
  width="100%"
  alt="Let's build something worth building"
/>

<i>
Interested in RTL, computer architecture, FPGA, ASIC, RISC-V,
AI hardware and ambitious engineering systems.
</i>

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
<img src="https://img.shields.io/badge/GitHub-EXPLORE%20MY%20BUILDS-181717?style=for-the-badge&logo=github&logoColor=white">
</a>

<br><br>

### `Architecture → RTL → Verification → Timing → Hardware`

<br>

<sub>
© 2026 Yuvraj Singh · Building digital systems from architecture to silicon.
</sub>

<br><br>

<img
  width="100%"
  src="https://capsule-render.vercel.app/api?type=waving&height=90&section=footer&color=0:F5C542,50:B8860B,100:0D1117"
/>

</div>
