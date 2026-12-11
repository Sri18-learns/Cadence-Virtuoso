# Differential Amplifier: Cadence Virtuoso Simulation

Schematic and DC simulation results for an NMOS differential amplifier with resistive loads and a transistor tail current source, designed and simulated in **Cadence Virtuoso (ADE L)** using the **Spectre** simulator on a 180 nm process.

## Contents

- [Circuit Description](#circuit-description)
- [Schematic](#schematic)
- [Simulations](#simulations)
  - [1. DC sweep of the differential input](#1-dc-sweep-of-the-differential-input)
  - [2. Tail current and output vs. Vbias](#2-tail-current-and-output-vs-vbias)
  - [3. Transistor operating regions](#3-transistor-operating-regions)
- [Tools](#tools)
- [Repository Structure](#repository-structure)

## Circuit Description

| Item | Value |
| --- | --- |
| Topology | Differential pair with resistive loads and a tail current source |
| Supply (VDD) | 1.8 V |
| Input transistors | NM0, NM1 (`nmos1`), W = 2 µm, L = 180 nm, m = 1 |
| Tail transistor | NM2 (`nmos1`), W = 2 µm, L = 180 nm, m = 1 |
| Load resistors | R0 = R1 = 1 kΩ |
| Input bias | V1 = V2 = 900 mV (DC) |
| Tail bias | V3 = `Vbias` (swept in simulation) |
| Outputs | `Vo+` (drain of NM0), `Vo-` (drain of NM1) |
| Simulator | Spectre (`spectre aps`) |

NM2 is biased by `Vbias` and sets the tail current. That current is split between NM0 and NM1 according to the differential input voltage, and the resistor loads convert the current difference into the differential output `Vo+ − Vo-`.

## Schematic

![Differential amplifier schematic](images/01_schematic.png)

<details>
<summary>Full Virtuoso schematic editor view</summary>

![Virtuoso schematic window](images/02_schematic_ade_window.png)

</details>

## Simulations

### 1. DC sweep of the differential input

DC sweep of the input voltage from 0 to 1.8 V. The outputs cross over at about 0.9 V, where the inputs are balanced (V1 = V2 = 900 mV) and the two output voltages are equal.

![Vo+ and Vo- vs DC input](images/03_dc_sweep_vo_vs_vin.png)

The same sweep with the derivative of the output overlaid (right axis) to show the small-signal gain. The slope peaks near the 0.9 V crossover and falls toward zero as the pair switches fully to one side.

![Vo+, Vo- and gain vs DC input](images/04_dc_sweep_vo_with_gain.png)

### 2. Tail current and output vs. Vbias

Sweeping `Vbias` from 0 to 1.8 V. The tail current (NM2 drain current) is zero below roughly 0.4 V and rises towards about 300 µA at 1.8 V.

![NM2 drain current vs Vbias](images/05_tail_current_vs_vbias.png)

As tail current increases, the voltage drop across the 1 kΩ load increases, so `Vo+` falls from VDD (1.8 V) toward about 1.64 V.

![Vo+ vs Vbias](images/06_vo_vs_vbias.png)

### 3. Transistor operating regions

Operating region of NM0 and NM2 as `Vbias` is swept. The y-axis uses Spectre's `region` enumeration:

| Value | Region |
| --- | --- |
| 0 | Cutoff |
| 1 | Triode |
| 2 | Saturation |
| 3 | Subthreshold |

![Operating regions of NM0 and NM2 vs Vbias](images/07_operating_regions_vs_vbias.png)

Approximate observations from the plot:

- Both transistors are off at low `Vbias`, then move into subthreshold at about 0.3 V.
- NM0 reaches saturation at about 0.65 V and stays there.
- NM2 reaches saturation at about 0.57 V, then drops into triode at about 0.85 V. For a proper current source, keep `Vbias` in the range where NM2 stays in saturation.

## Tools

- Cadence Virtuoso Analog Design Environment L (ADE L)
- Cadence Virtuoso Visualization & Analysis XL
- Spectre simulator

## Repository Structure

```text
.
├── README.md
└── images/
    ├── 01_schematic.png
    ├── 02_schematic_ade_window.png
    ├── 03_dc_sweep_vo_vs_vin.png
    ├── 04_dc_sweep_vo_with_gain.png
    ├── 05_tail_current_vs_vbias.png
    ├── 06_vo_vs_vbias.png
    └── 07_operating_regions_vs_vbias.png
```
