---
layout: project
title: Automotive Air-Conditioning Redesign
description: Evaluating an R-1234yf replacement for an R-134a system at the same 6.50 kW cooling load.
technologies:
  - MAE 2210 Thermodynamics
  - Excel property tables
featured: true
image: /assets/images/refrigeration-cycle.png
imagealt: Flow diagram of the compressor, condenser, expansion valve, and evaporator.
---

## Design objective

For MAE 2210, I modeled a refrigerant conversion in an automotive air-conditioning system. I held cooling capacity and saturation temperatures fixed, then compared the operating pressures, compressor demand, and condenser load against the supplied R-134a baseline.

| Design condition | Value |
| :--- | ---: |
| Evaporator cooling capacity | 6.50 kW |
| Evaporator saturation temperature | 5°C |
| Condenser saturation temperature | 50°C |
| Compressor isentropic efficiency | 75% |
| Suction superheat | 0 K |
| Condenser outlet subcooling | 0 K |

The model assumes steady operation, negligible pressure losses and changes in kinetic and potential energy, and constant enthalpy through the expansion valve. The cycle diagram above follows the refrigerant from compressor inlet (1) through compressor discharge (2), condenser outlet (3), and expansion-valve outlet (4).

## Refrigerant properties and operating pressures

I used the 5°C and 50°C rows of the supplied R-1234yf saturation table. Both temperatures appear directly in the workbook.

| Saturation property | 5°C | 50°C |
| :--- | ---: | ---: |
| Pressure (bar absolute) | 3.73075 | 13.023 |
| Liquid enthalpy (kJ/kg) | 206.51 | 269.85 |
| Vapor enthalpy (kJ/kg) | 366.52 | 391.98 |
| Liquid entropy (kJ/(kg·K)) | 1.0234 | 1.2312 |
| Vapor entropy (kJ/(kg·K)) | 1.5987 | 1.6092 |
| Vapor specific volume (m³/kg) | 0.048235 | 0.01318 |

The low side operates at **P₁ = P₄ = 3.73075 bar absolute**, and the high side operates at **P₂ = P₃ = 13.023 bar absolute**. The compressor pressure ratio is **P₂/P₁ = 13.023/3.73075 = 3.491**, compared with 3.64 for R-134a.

## Cycle state calculations

**Compressor inlet and condenser outlet.** State 1 is saturated vapor at 5°C, so h₁ = 366.52 kJ/kg, s₁ = 1.5987 kJ/(kg·K), and v₁ = 0.048235 m³/kg. State 3 is saturated liquid at 50°C, so h₃ = 269.85 kJ/kg.

**Expansion-valve outlet.** Throttling gives h₄ = h₃. At 5°C the outlet enthalpy falls between the saturated-liquid and saturated-vapor values, giving the vapor mass fraction

> x₄ = (h₄ − h_f)/(h_g − h_f)  
> = (269.85 − 206.51)/(366.52 − 206.51) = **0.3959**.

**Ideal compressor discharge.** At 13.023 bar absolute, s₂s = s₁ lies between s_f = 1.2312 and s_g = 1.6092 kJ/(kg·K), putting state 2s inside the saturation dome. Interpolating by quality at 50°C gives

> x₂s = (s₁ − s_f)/(s_g − s_f)  
> = (1.5987 − 1.2312)/(1.6092 − 1.2312) = **0.97222**.
>
> h₂s = h_f + x₂s(h_g − h_f)  
> = 269.85 + 0.97222(391.98 − 269.85) = **388.588 kJ/kg**.

**Actual compressor discharge.** Applying the 75% compressor efficiency gives

> h₂ = h₁ + (h₂s − h₁)/η_c  
> = 366.52 + (388.588 − 366.52)/0.75 = **395.943 kJ/kg**.

This exceeds the high-side saturated-vapor enthalpy of 391.98 kJ/kg, so the actual outlet is superheated.

| State | P (bar abs.) | Temperature or phase | h (kJ/kg) | Additional properties |
| :--- | ---: | :--- | ---: | :--- |
| 1 | 3.73075 | 5°C, saturated vapor | 366.52 | s = 1.5987 kJ/(kg·K), v = 0.048235 m³/kg |
| 2s | 13.023 | 50°C, saturated mixture | 388.59 | s = 1.5987 kJ/(kg·K), x = 0.9722 |
| 2 | 13.023 | Superheated vapor | 395.94 | — |
| 3 | 13.023 | 50°C, saturated liquid | 269.85 | — |
| 4 | 3.73075 | 5°C, saturated mixture | 269.85 | x = 0.3959 |

## System performance

The evaporator energy balance determines how much refrigerant must circulate. The compressor and condenser balances then give the power and heat rejection.

| Quantity | Calculation |
| :--- | :--- |
| Refrigeration effect | q_e = h₁ − h₄ = 366.52 − 269.85 = **96.67 kJ/kg** |
| Refrigerant mass flow | ṁ = Q̇_e/q_e = 6.50/96.67 = **0.06724 kg/s** |
| Compressor power | Ẇ_c = ṁ(h₂ − h₁) = 0.06724(395.943 − 366.52) = **1.978 kW** |
| Cooling COP | COP = Q̇_e/Ẇ_c = 6.50/1.978 = **3.285** |
| Condenser heat rejection | Q̇_c = Q̇_e + Ẇ_c = 6.50 + 1.978 = **8.478 kW** |
| Compressor inlet volume flow | V̇₁ = ṁv₁ = 0.06724 × 0.048235 = **0.003243 m³/s**, or **11.676 m³/h** |

## Comparison with the R-134a baseline

Percent changes are calculated as 100 × (new − baseline)/baseline. For example, the required mass flow rises by 100 × (0.06724 − 0.05031)/0.05031 ≈ **33.65%**. The low-side pressure rises by 3.73075 − 3.626 = **0.10475 bar**, and the high-side pressure falls by 13.023 − 13.189 = **−0.166 bar**.

| Quantity | R-134a | R-1234yf | Change |
| :--- | ---: | ---: | ---: |
| Evaporator pressure (bar abs.) | 3.626 | 3.731 | +2.89% |
| Condenser pressure (bar abs.) | 13.189 | 13.023 | −1.26% |
| Pressure ratio | 3.64 | 3.49 | −4.10% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.18% |
| Mass flow (kg/s) | 0.05031 | 0.06724 | +33.65% |
| Discharge enthalpy (kJ/kg) | 286.22 | 395.94 | — |
| Compressor power (kW) | 1.79 | 1.98 | +10.52% |
| Cooling COP | 3.63 | 3.29 | −9.49% |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +2.27% |
| Inlet volume flow (m³/h) | 10.19 | 11.68 | +14.58% |

The discharge enthalpies use their respective refrigerant tables’ reference datums.

## What the conversion means for the hardware

The replacement refrigerant absorbs less heat per kilogram, so the mass flow increases by 33.65%. Its smaller suction specific volume limits the increase in compressor inlet volumetric flow to 14.58%. Since V̇₁ = η_v V_d N, at the same speed and volumetric efficiency the displacement ratio is **11.676/10.19 ≈ 1.1458**, or **14.58% more displacement**.

The expansion valve must meter the higher mass flow while the pressure drop across it falls from **9.563 to 9.292 bar**. The compressor draws about **0.188 kW** more power, and the condenser must reject about **0.188 kW** more heat. These changes point to three checks before selecting components: compressor displacement and power, expansion-valve flow capacity, and condenser capacity at the specified operating point.

*Sources: MAE 2210 Homework 11 R-134a baseline and the supplied R-1234yf property workbook, Temperature Table rows 13 and 22.*
