# 4-Tap Moving Average Filter

## Overview
This repository contains the design and simulation of a 4-Tap Moving Average Filter, built and verified using the open-source EDA tool, eSim. 

Moving average filters are fundamental in digital signal processing for smoothing out short-term fluctuations and highlighting longer-term trends or cycles. This project demonstrates the end-to-end schematic design and waveform verification of the filter architecture.

### Circuit Schematic
![Filter Schematic](sim/schematic.png)

### Simulation Waveforms
![Filter Waveforms](sim/waveform.png)

## Repository Structure
* **`src/`**: Contains the circuit schematic (`.sch`) and netlist (`.cir`) files.
* **`sim/`**: Contains simulation output waveforms showcasing the signal smoothing.
* **`docs/`**: Contains the formal project report and presentation documentation.

## Tools Used
* **eSim**: Open-source EDA tool for circuit design and simulation.
* **Ngspice**: Mixed-level/mixed-signal circuit simulator.
