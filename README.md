# NMOS Cascode Current Mirror – Cadence Virtuoso

## 📌 Project Overview
This project involves the design and simulation of an **NMOS Cascode Current Mirror** using Cadence Virtuoso with the GPDK90 technology library.

A cascode current mirror is an improved version of a conventional current mirror that provides higher output resistance, better current stability, and reduced dependence of the output current on the output voltage.

The circuit uses cascaded NMOS transistors to improve current mirroring accuracy and minimize channel-length modulation effects.

## 🛠️ Tools & Technology
- **EDA Tool:** Cadence Virtuoso
- **Technology:** GPDK90
- **Simulation:** Cadence Spectre
- **Analysis:** DC Operating Point and DC Sweep

## 🎯 Objectives
- Design an NMOS cascode current mirror from scratch.
- Understand the operation of cascode-connected MOSFETs.
- Analyze current mirroring characteristics.
- Study the effect of output voltage on mirrored current.
- Investigate the improvement in output resistance compared to a basic current mirror.

## ⚙️ Circuit Description
The circuit consists of:
- Reference current branch to establish the required bias current.
- NMOS current mirror transistors to replicate the reference current.
- Cascode transistors to increase output resistance.
- Bias voltage connections to maintain the MOSFETs in saturation.

The cascode arrangement improves current-source characteristics by reducing variations in the drain-source voltage of the mirroring transistor.

## 📊 Simulation and Analysis

The following analyses are performed:

1. **DC Operating Point Analysis**
   - Verify the operating region of each MOSFET.
   - Observe drain current, transconductance (gm), and output conductance (gds).
   - Confirm that the transistors operate in saturation.

2. **DC Sweep Analysis**
   - Sweep the output voltage.
   - Plot output current against output voltage.
   - Observe current stability over the output voltage range.
   - Identify the compliance voltage.

## 📈 Key Observations
- Cascode configuration provides higher output resistance.
- Output current exhibits improved stability against output voltage variations.
- Channel-length modulation effects are reduced.
- Proper biasing is essential to maintain saturation in all MOSFETs.

## 📁 Repository Contents
- `schematic/` – Circuit schematic designed in Cadence Virtuoso.
- `simulation/` – DC simulation results and waveforms.
- `README.md` – Project documentation.

## 🎓 Learning Outcomes
- Practical understanding of NMOS cascode current mirror architecture.
- MOSFET biasing and saturation-region analysis.
- Understanding the relationship between output resistance and current stability.
- Hands-on experience with analog circuit design and simulation using Cadence Virtuoso.

## 🚀 Future Improvements
- Compare conventional and cascode current mirrors.
- Calculate and verify small-signal output resistance.
- Perform corner and temperature analysis.
- Investigate the effect of transistor sizing on current matching.

---
**Designed and Simulated using Cadence Virtuoso | GPDK90 Technology**
