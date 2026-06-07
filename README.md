# Single-Stage CMOS Differential Amplifier — Cadence Virtuoso

Design and simulation of a single-stage CMOS operational amplifier using gpdk90 technology in Cadence Virtuoso.

## Overview

| Parameter | Value |
|---|---|
| Technology | gpdk90 (90 nm CMOS) |
| Supply voltage (VDD) | 1.8 V |
| Reference current (Iref) | 20 µA |
| Input frequency | 1 MHz |
| Input amplitude | ±1 mV differential |

## Circuit

Single-stage differential amplifier with current mirror active load:

| Device | Type | W (µm) | L (µm) | Function |
|---|---|---|---|---|
| NM0, NM1 | NMOS | 0.2 | 1 | Differential input pair |
| NM2, NM3 | NMOS | 0.5 | 1 | Current mirror tail |
| PM1, PM2 | PMOS | 1.0 | 1 | Active load |

## Results

### DC Analysis

All transistors verified in saturation (VDS > VGS − VTH):

| Device | Vgs (V) | Vds (V) | Id (µA) | gm (µS) |
|---|---|---|---|---|
| NM0 | 0.68 | 0.22 | 6.64 | 22.72 |
| NM1 | 0.68 | 1.09 | 6.63 | 22.72 |
| PM1 | −0.48 | 0.48 | 6.63 | 37.28 |
| PM2 | −0.48 | 0.48 | 6.63 | 37.28 |

### AC Analysis

- **Differential gain** = 20 log[Vout / (VIP − VIN)] = **30.5 dB**
- Frequency sweep: 1 Hz to 10 MHz
- Gain flat across low-frequency range; rolls off at high frequency

### Transient Analysis

- Input: 900 mV ± 1 mV sinusoidal at 1 MHz (differential)
- Output: amplified sinusoidal waveform confirmed
- Correct phase relationship between inverting and non-inverting inputs verified

## Tools Used

- Cadence Virtuoso Schematic Editor
- Cadence Virtuoso ADE (Analog Design Environment)
- Spectre simulator
