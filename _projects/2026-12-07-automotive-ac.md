---
layout: project
title: Automotive A/C Refrigerant Conversion
description: Modeling an R-1234yf replacement for an R-134a system at the same cooling load.
technologies:
  - Thermodynamics
  - Excel property tables
featured: true
image: /assets/images/refrigeration-cycle.png
imagealt: Flow diagram of the compressor, condenser, expansion valve, and evaporator.
---

## Design objective

The R-1234yf cycle must deliver 6.50 kW of cooling at an evaporator saturation temperature of 5°C and a condenser saturation temperature of 50°C. The model assumes steady operation, negligible pressure losses and kinetic and potential energy changes, saturated vapor at the compressor inlet, saturated liquid at the condenser outlet, isenthalpic throttling, and 75% compressor isentropic efficiency.

## Cycle analysis

I used saturation-table data and steady-flow energy balances to model the four components. The ideal compressor outlet falls inside the saturation dome. I used the outlet entropy to interpolate between the saturated liquid and vapor enthalpies, then used the compressor efficiency to obtain the superheated actual outlet.

| State | P (bar abs.) | Temperature or phase | h (kJ/kg) |
|:--|--:|:--|--:|
| 1 | 3.73075 | 5°C, saturated vapor | 366.52 |
| 2s | 13.023 | 50°C, mixture, x = 0.9722 | 388.59 |
| 2 | 13.023 | Superheated vapor | 395.94 |
| 3 | 13.023 | 50°C, saturated liquid | 269.85 |
| 4 | 3.73075 | 5°C, mixture, x = 0.3959 | 269.85 |


## Results

| Quantity | R-134a | R-1234yf | Change |
|:--|--:|--:|--:|
| Evaporator pressure (bar abs.) | 3.626 | 3.731 | +2.89% |
| Condenser pressure (bar abs.) | 13.189 | 13.023 | -1.26% |
| Pressure ratio | 3.64 | 3.49 | -4.10% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | -25.18% |
| Mass flow (kg/s) | 0.05031 | 0.06724 | +33.65% |
| Discharge enthalpy (kJ/kg) | 286.22 | 395.94 | — |
| Compressor power (kW) | 1.79 | 1.98 | +10.52% |
| Cooling COP | 3.63 | 3.29 | -9.49% |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +2.27% |
| Inlet volume flow (m³/h) | 10.19 | 11.68 | +14.58% |


R-1234yf absorbs less heat per kilogram in the evaporator, so the refrigerant mass flow must increase by 33.65%. Its smaller suction specific volume offsets part of that increase, leaving inlet volumetric flow 14.58% higher. At equal compressor speed and volumetric efficiency, the required displacement ratio is **1.1458**, or **14.58% larger displacement**.

Compressor power increases by 0.188 kW and cooling COP falls by 0.345 at the same cooling load. The condenser must reject an additional 0.188 kW. The evaporator pressure rises by 0.105 bar, the condenser pressure falls by 0.166 bar, and the pressure ratio falls from 3.64 to 3.49.

The expansion-valve pressure drop falls from 9.563 to 9.292 bar while the required mass flow rises. The valve must meter the higher flow at the revised pressure drop and with the replacement refrigerant's liquid properties. Its capacity and control therefore need to be checked alongside compressor displacement.

[Download the worked calculations]({{ '/assets/MAE2210_HW11_Solution.pdf' | relative_url }})
