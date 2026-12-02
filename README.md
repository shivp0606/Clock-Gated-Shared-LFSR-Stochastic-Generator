
# Low Power Clock-Gated Shared LFSR-Based Stochastic Number Generator with Optimized Correlation for FPGA Applications

**Research Area:** FPGA Design | Low-Power Digital Systems | Stochastic Computing

**Technology:** Verilog HDL, Xilinx Vivado, FPGA

**Key Concepts:** Shared LFSR Architecture, Clock Gating, Stochastic Number Generation, Correlation Analysis, Power Optimization

## Project Overview

This repository documents the design and evaluation of a shared Linear Feedback Shift Register (LFSR)-based Stochastic Number Generator (SNG) for FPGA applications.

Stochastic computing represents numerical values using bitstreams, enabling certain arithmetic operations to be implemented with relatively simple digital logic. However, the quality of these operations depends on the statistical properties of the generated streams, particularly their correlation.

The architecture investigated in this project combines:

- A shared 10-bit LFSR for pseudo-random sequence generation
- Parallel comparator logic for stochastic bitstream generation
- Output permutation and complementation for stream diversification
- Correlation evaluation logic
- Flip-flop-based clock-gating logic intended to reduce switching activity

The repository includes Verilog source files, simulation testbenches, and Vivado screenshots for the base and clock-gated design variants.

The design and experimental results are described in the research paper:

**"Low Power Clock-Gated Shared LFSR-Based Stochastic Number Generator with Optimized Correlation for FPGA Applications"**

Presented in the context of IEEE ACROSET 2026.

---

## 1. Design Objectives

The project investigates three main challenges in LFSR-based stochastic number generation.

### 1.1 Sequence Length

An LFSR with a short repeating sequence can limit the number of pseudo-random samples available for stochastic computations.

The proposed architecture uses a 10-bit LFSR instead of the conventional 8-bit reference discussed in the paper.

For maximal-length LFSRs:

| LFSR Width | Maximum Nonzero Sequence Length |
|---|---:|
| 8-bit | 255 states |
| 10-bit | 1,023 states |

The theoretical sequence-length increase is:

**Sequence-length increase = ((1023 - 255) / 255) × 100 = 301.2%**

This is approximately a 300% increase.

These values describe the theoretical sequence lengths of maximal-length LFSRs. A separate complete-period verification would be needed to establish that a particular RTL implementation visits all 1,023 nonzero states.

### 1.2 Inter-Stream Correlation

When stochastic bitstreams are highly correlated, they can introduce errors into probability-based arithmetic operations.

The shared-LFSR architecture uses different selections of direct and complemented LFSR output bits for its comparator paths.

The design also includes modules for evaluating positive and negative correlation cases.

### 1.3 Switching Power

Sequential circuits consume dynamic power through signal transitions and clock activity.

The optimized architecture introduces clock-gating logic intended to reduce unnecessary switching when stochastic number generation is disabled.

The paper evaluates the power benefit of this architecture using Xilinx Vivado.

---

## 2. System Architecture

The overall design contains the following functional blocks.

### 2.1 Shared 10-Bit LFSR

The LFSR generates a pseudo-random sequence using sequential logic and feedback connections.

The generated state bits are shared by multiple stochastic conversion paths, reducing the need for separate random-number-generation blocks.

The architecture also provides complemented state signals for alternative input mappings.

### 2.2 Parallel Comparator Network

Comparator logic converts the LFSR-generated values into stochastic output bitstreams using programmable input thresholds.

Two comparator paths use different mappings of the shared LFSR outputs.

### 2.3 Correlation Evaluation

The RTL includes dedicated modules for correlation evaluation:

- `scc.v`
- `scc_less_than_zero.v`
- `total_scc.v`

These modules implement the project's correlation-evaluation structure and select between encoded correlation outputs.

### 2.4 Clock-Gating Logic

The optimized design adds a clock-gating module:

`flipflop_based_clk.v`

Its intended function is to control the clock supplied to the stochastic generation circuitry according to an enable signal.

The repository includes the RTL representation of this mechanism. See the implementation notes below for the current source-level verification limitation.

---

## 3. Base Design

The `01-Base-Design` directory contains the 10-bit design variant without the additional clock-gating logic used in the optimized version.

It includes the LFSR, comparator network, correlation logic, and a simulation testbench.

### RTL Files

[View Base Design HDL](01-Base-Design/hdl/)

[View Base Design Testbench](01-Base-Design/tb/scc10bit_tb.v)

### Functional Simulation

![Base Design Functional Simulation](01-Base-Design/assets/base_functional_test.png)

### Input/Output Verification

![Base Design IO Verification](01-Base-Design/assets/base_io_verification.png)

### Hierarchical Design

![Base Design Hierarchy](01-Base-Design/assets/base_heirarchical.png)

### Resource Utilization

![Base Design Resource Utilization](01-Base-Design/assets/base_resource_utilization.png)

### Timing Analysis

![Base Design Timing Report](01-Base-Design/assets/base_timing_signoff.png)

### Power Analysis

![Base Design Power Report](01-Base-Design/assets/base_power_summary.png)

[View Base Design Schematic (PDF)](01-Base-Design/assets/lfsr%20base%20schematic.pdf)

---

## 4. Optimized Clock-Gated Design

The `02-Optimized-Design` directory contains the variant incorporating clock-gating RTL alongside the shared LFSR and correlation-evaluation modules.

The main architectural difference is the addition of an enable-controlled gated-clock path.

### RTL Files

[View Optimized Design HDL](02-Optimized-Design/hdl/)

[View Clock-Gating Module](02-Optimized-Design/hdl/flipflop_based_clk.v)

[View Optimized Design Testbench](02-Optimized-Design/tb/scc10bit_tb.v)

### System Simulation

![Optimized Design System Simulation](02-Optimized-Design/assets/waveform_system_test.png)

### Stochastic Waveform Analysis

![Stochastic Waveform](02-Optimized-Design/assets/waveform_stochastic_jitter.png)

### Clock-Gating Verification Evidence

![Clock-Gating Verification](01-Base-Design/assets/clock_gating_verification.png)

### Hierarchical Power Analysis

![Hierarchical Power Analysis](02-Optimized-Design/assets/hierarchical_power.png)

### FPGA Device Floorplan

![FPGA Device Floorplan](02-Optimized-Design/assets/device_floorplan.png)

### Resource Utilization

![Optimized Resource Utilization](02-Optimized-Design/assets/resource_utilization.png)

### Timing Analysis

![Optimized Timing Report](02-Optimized-Design/assets/timing_signoff.png)

### Power Analysis

![Optimized Power Report](02-Optimized-Design/assets/power_summary.png)

[View Optimized Design Schematic (PDF)](02-Optimized-Design/assets/lfsr%20optimized%20schematic.pdf)

---

## 5. Experimental Results

The research paper compares an 8-bit reference architecture, a 10-bit design without clock gating, and the proposed 10-bit clock-gated design.

### 5.1 Power, Timing, and Resource Comparison

| Metric | 8-Bit Reference | 10-Bit Without Clock Gating | 10-Bit With Clock Gating |
|---|---:|---:|---:|
| Total Estimated Power | 1.542 W | 1.711 W | 0.457 W |
| Critical Delay | 3.521 ns | 3.521 ns | 3.521 ns |
| Slice LUTs | 18 | 24 | 24 |

*Source: Table I of the research paper.*

### 5.2 Power Reduction

**Compared with the 8-bit reference:**

Power reduction = ((1.542 - 0.457) / 1.542) × 100

**Result: approximately 70.35% lower estimated total power**

**Compared with the ungated 10-bit design:**

Power reduction = ((1.711 - 0.457) / 1.711) × 100

**Result: approximately 73.30% lower estimated total power**

These comparisons use the total estimated on-chip power figures reported in the paper. They should not be described as separately measured dynamic-power reductions.

### 5.3 Timing

The paper reports a critical-path delay of **3.521 ns** for the evaluated configurations.

For the optimized implementation, the reported delay breakdown is:

| Component | Delay |
|---|---:|
| Logic Delay | 2.876 ns |
| Net Delay | 0.646 ns |
| Total Critical Delay | 3.521 ns |

The logic and net values are rounded, so their displayed sum can differ slightly from the reported total.

### 5.4 FPGA Resource Utilization

The proposed design is reported to use:

| Resource | Reported Utilization |
|---|---:|
| Slice LUTs | 24 |
| Slice Registers | 40 |

These are FPGA synthesis resource metrics, not ASIC silicon-area measurements.

### 5.5 Correlation Analysis

The design includes logic for evaluating inter-stream correlation using stochastic outputs generated from a shared LFSR.

The original project README reports an SCC comparison of 0.26 to 0.10, corresponding to a 61.5% reduction.

However, the numerical values and associated experimental conditions are not separately presented in the paper's main comparison table. That reduction is therefore not treated here as an independently reproduced result.

The repository retains the correlation-evaluation RTL and associated simulation evidence for examination.

---

## 6. Verilog Implementation

The project is organized into two design directories.

```text
Clock-Gated-Shared-LFSR-Stochastic-Generator/
├── README.md
├── LICENSE
│
├── 01-Base-Design/
│   ├── hdl/
│   │   ├── CMP.v
│   │   ├── DFF_SRFF.v
│   │   ├── Ei10tBit.v
│   │   ├── LFSR.v
│   │   ├── scc.v
│   │   ├── scc_less_than_zero.v
│   │   └── total_scc.v
│   ├── tb/
│   │   └── scc10bit_tb.v
│   └── assets/
│       └── Vivado reports, waveforms and schematic
│
└── 02-Optimized-Design/
    ├── hdl/
    │   ├── CMP.v
    │   ├── DFF.v
    │   ├── DFF_SRFF.v
    │   ├── Ei10tBit.v
    │   ├── LFSR.v
    │   ├── flipflop_based_clk.v
    │   ├── scc.v
    │   ├── scc_less_than_zero.v
    │   └── total_scc.v
    ├── tb/
    │   └── scc10bit_tb.v
    └── assets/
        └── Vivado reports, waveforms and schematic
```

The directories use the actual names and capitalization from the uploaded repository.

---

## 7. Simulation and Verification

The repository includes separate Verilog testbenches for the base and optimized design variants.

The provided tests apply several input pairs to the correlation-evaluation module.

Simulation evidence is preserved through the Vivado waveform screenshots.

The included materials document:

- Input stimulus generation
- LFSR and comparator simulation
- Encoded correlation-output behavior
- Clock-gating design experiments
- FPGA synthesis, utilization, timing, and power reporting

### Implementation and Reproducibility Notes

The RTL and testbenches are included as archived design artifacts.

In the current optimized source, the `flipflop_based_clk.v` module contains an internal `enable` wire that is not driven. The clock-gating implementation therefore requires correction and renewed simulation before the supplied RTL can be considered independently reproducible.

The published power and timing results are presented as results reported in the paper and accompanying Vivado evidence, not as outcomes of a newly executed verification run of the archived source.

The 8-bit reference implementation used in the paper's comparison is not included as a separate source directory.

---

## 8. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Verilog HDL | LFSR, comparator, correlation and clock-control RTL |
| Xilinx Vivado | FPGA synthesis and implementation analysis |
| Vivado Simulator | Functional simulation and waveform analysis |
| FPGA LUTs and Registers | Synthesis resource utilization |
| Static Timing Analysis | Critical-path evaluation |
| Vivado Power Analysis | Estimated on-chip power consumption |

---

## 9. Potential Applications

The architecture is relevant to several areas of digital hardware research.

**Stochastic Computing:** Generation of bitstreams for probability-based arithmetic.

**Machine-Learning Hardware:** Investigation of stochastic representations in approximate arithmetic and accelerators.

**Digital Signal Processing:** Hardware-efficient stochastic processing methods.

**FPGA Design:** Shared sequential resources, clock-control techniques, and power-aware architecture exploration.

**Hardware Testing:** Pseudo-random sequence generation for selected test and verification applications.

These are potential application areas; they are not claims that the design was deployed in each application.

---

## 10. Research Publication

**Title:** Low Power Clock-Gated Shared LFSR-Based Stochastic Number Generator with Optimized Correlation for FPGA Applications

**Venue:** IEEE International Conference ACROSET 2026

**Year:** 2026

The paper discusses the shared-LFSR architecture, clock-gating approach, correlation considerations, FPGA implementation, and experimental comparisons.

The quantitative results presented in this README are derived from the paper and the repository's existing documentation.


**Research Paper:** [View IEEE ACROSET 2026 Research Paper (PDF)](docs/IEEE_ACROSET_2026_Research_Paper.pdf)

---

## 11. Key Takeaways

This project explores low-power digital architecture techniques for stochastic number generation on FPGAs.

The main documented outcomes are:

- Investigation of a shared 10-bit LFSR architecture for stochastic bitstream generation
- Theoretical sequence-length increase from 255 to 1,023 nonzero states
- Implementation of Verilog modules for LFSR, comparator and correlation evaluation
- Integration of clock-gating RTL into an optimized design variant
- Reported total-power reduction of approximately 70.35% against the 8-bit reference
- Reported total-power reduction of approximately 73.30% against the ungated 10-bit design
- Reported critical-path delay of 3.521 ns
- FPGA synthesis evidence showing 24 LUTs and 40 registers for the optimized design

The repository provides an overview of the design methodology and its reported experimental findings, together with source files and verification artifacts for further study.
