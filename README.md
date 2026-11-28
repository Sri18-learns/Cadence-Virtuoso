# Cadence-Virtuoso : CS Amplifier
Analog VLSI Design
#1. Common-Source (CS) Amplifier:
# Common-Source Amplifier: Cadence Virtuoso Simulation

Schematic and simulation results for an NMOS **common-source amplifier** with a resistive load, designed and simulated in **Cadence Virtuoso (ADE L)** using the **Spectre** simulator on a 180 nm process. The work covers three analyses:

1. DC transfer characteristic of the amplifier
2. DC characterisation of a single NMOS: I<sub>D</sub> and g<sub>m</sub>/I<sub>D</sub> vs. V<sub>GS</sub>, and I<sub>D</sub> vs. V<sub>DS</sub>
3. Transient (small-signal) analysis, giving a voltage gain of about −4

## Contents

- [Circuit Description](#circuit-description)
- [Schematic](#schematic)
- [1. DC Transfer Characteristic](#1-dc-transfer-characteristic)
- [2. NMOS DC Characterisation](#2-nmos-dc-characterisation)
- [3. Transient Analysis](#3-transient-analysis)
- [Tools](#tools)
- [Repository Structure](#repository-structure)

## Circuit Description

| Item | Value |
| --- | --- |
| Topology | Common-source amplifier with resistive load |
| Supply (V<sub>DD</sub>) | 1.8 V |
| Transistor | NM0 (`nmos1`), W = 2 µm, L = 180 nm, m = 1 |
| Load resistor (R<sub>D</sub>) | 5 kΩ (R0) |
| Transient input | Sine, 10 mV amplitude, 1 GHz, on a DC bias of about 650 mV |
| Output node | `p_inout` (drain of NM0) |
| Simulator | Spectre (`spectre aps`), T = 27 °C |

## Schematic

![Common-source amplifier schematic](images/01_cs_amp_schematic.png)

V2 is the 1.8 V supply, R0 is the drain load, and V1 drives the gate with a sinusoidal source.

## 1. DC Transfer Characteristic

DC sweep of the design variable `v` (the input voltage) from 0 to 1.8 V in 0.01 V steps, plotting the output node `net4`.

![DC transfer characteristic](images/02_dc_transfer_characteristic.png)

The output stays near V<sub>DD</sub> (1.8 V) while the transistor is off (below roughly 0.4 V input), falls steeply through the region where the transistor is in saturation, and levels off at about 0.1 V once the device is in triode. The amplifier is used in the steep middle section, where the gain is highest.

<details>
<summary>Simulation setup</summary>

![ADE DC sweep setup](images/02a_setup_transfer_sweep.png)

</details>

## 2. NMOS DC Characterisation

A single NMOS (NM0, W = 2 µm, L = 180 nm) with separate DC sources on the gate (`Vgs`) and drain (`Vds`), used to find a suitable bias point.

![NMOS test schematic](images/03_nmos_test_schematic.png)

### I<sub>D</sub> and g<sub>m</sub>/I<sub>D</sub> vs. V<sub>GS</sub>

V<sub>GS</sub> is swept from 0 to 1.8 V with V<sub>DS</sub> fixed at 1.8 V. The drain current rises to about 1.3 mA at V<sub>GS</sub> = 1.8 V, while g<sub>m</sub>/I<sub>D</sub> (right axis) is highest in weak inversion and falls as the device moves into strong inversion.

![Id and gm/Id vs Vgs](images/04_id_and_gmid_vs_vgs.png)

| Drain current | g<sub>m</sub>/I<sub>D</sub> |
| --- | --- |
| ![Id vs Vgs](images/06_id_vs_vgs.png) | ![gm/Id vs Vgs](images/05_gmid_vs_vgs.png) |

The marker on the g<sub>m</sub>/I<sub>D</sub> plot reads about 28.5 V<sup>−1</sup> at V<sub>GS</sub> = 72 mV, near the weak-inversion limit.

<details>
<summary>Simulation setup</summary>

![ADE Vgs sweep setup](images/03a_setup_vgs_sweep.png)

![Saving gm/Id as an operating-point parameter](images/03b_setup_save_operating_point.png)

> In the screenshots the drain voltage variable is named `Vss`. This is a naming slip; it is the drain-source voltage V<sub>DS</sub>.

</details>

### I<sub>D</sub> vs. V<sub>DS</sub>

V<sub>DS</sub> is swept from 0 to 1.8 V at fixed V<sub>GS</sub>. The current rises roughly linearly at first (triode), bends over as the device enters saturation, and then keeps rising slowly, which is the effect of channel-length modulation.

![Id vs Vds](images/07_id_vs_vds.png)

## 3. Transient Analysis

The gate is driven by a 10 mV, 1 GHz sine on top of a DC bias (about 650 mV), and the simulation runs for 5 ns.

**Input (`net1`)**: about 20 mV peak-to-peak around 0.65 V.

![Transient input](images/08_transient_input.png)

**Output (`p_inout`)**: the output is centred near 1.2 V and has a much larger swing, giving a gain of about **−4** (negative because the common-source stage inverts).

![Transient output](images/09_transient_output.png)

<details>
<summary>Simulation setup</summary>

![ADE transient setup](images/09a_setup_transient.png)

</details>

## Tools
- Cadence Virtuoso Analog Design Environment L (ADE L)
- Cadence Virtuoso Visualization & Analysis XL
- Spectre simulator

## Repository Structure
```text
.
├── README.md
└── images/
    ├── 01_cs_amp_schematic.png
    ├── 02_dc_transfer_characteristic.png
    ├── 02a_setup_transfer_sweep.png
    ├── 03_nmos_test_schematic.png
    ├── 03a_setup_vgs_sweep.png
    ├── 03b_setup_save_operating_point.png
    ├── 04_id_and_gmid_vs_vgs.png
    ├── 05_gmid_vs_vgs.png
    ├── 06_id_vs_vgs.png
    ├── 07_id_vs_vds.png
    ├── 08_transient_input.png
    ├── 09_transient_output.png
    └── 09a_setup_transient.png
```

