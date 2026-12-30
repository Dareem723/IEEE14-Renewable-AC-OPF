# Optimal Power Flow Analysis of the IEEE 14-Bus System Under High Solar and Wind Energy Penetration

## Overview

This research investigates the integration of solar and wind energy into the IEEE 14-bus power system using AC Optimal Power Flow (AC-OPF).

The study evaluates renewable energy dispatch, curtailment, voltage violations, transmission congestion, and generation costs under different operating conditions and assumed thermal limits.

Hourly weather data for Jeddah, Saudi Arabia, in 2025 were obtained from NASA POWER.

## Repository Structure

| Folder | Description |
|---|---|
| 1_Original_Baseline | Original IEEE 14-bus AC power flow, AC-OPF, and baseline validation |
| 2_Modified_AC_OPF | Modified voltage limits and independent MATPOWER validation |
| 3_Renewable_Energy_Modeling | Solar PV and wind generation modeling using hourly weather data |
| 4_Renewable_Integration | Corrective AC-OPF, extended penetration experiments, sensitivity analysis, and thermal constraint assessment |

## Methodology

1. Establish and validate the original IEEE 14-bus benchmark.
2. Apply modified voltage limits of 0.95–1.05 p.u.
3. Model solar and wind availability using NASA POWER weather data.
4. Identify operating violations using conventional AC power flow.
5. Apply corrective AC-OPF.
6. Evaluate renewable curtailment under different thermal configurations.
7. Extend renewable availability up to 100% of system demand.
8. Investigate the effects of transmission limits, curtailment penalties, and reactive power support.

## Key Findings

- Nine of the 64 main operating cases initially violated operating limits.
- All 64 cases satisfied the implemented numerical acceptance criteria after corrective AC-OPF.
- All 32 extended penetration experiments passed numerical validation.
- All 72 sensitivity experiments and eight thermal audit experiments passed numerical validation.

### Renewable Curtailment Thresholds

| Thermal configuration | Available penetration at 10% curtailment |
|---|---:|
| 125% | 15.79% |
| 150% | 18.19% |
| 200% | 22.96% |

### Results at 100% Renewable Availability

| Thermal configuration | Dispatched penetration | Curtailment |
|---|---:|---:|
| 125% | 28.25% | 71.75% |
| 150% | 30.14% | 69.86% |
| 200% | 33.93% | 66.07% |

The results demonstrate that increasing renewable generation alone does not guarantee greater renewable utilization. Transmission constraints must also be considered in renewable energy planning.

## Software and Tools

- Python
- Google Colab
- pandapower 3.5.6
- pvlib 0.16.1
- NumPy
- pandas
- Matplotlib
- MATLAB R2026a
- MATPOWER 8.1
- NASA POWER

## How to Run

The notebooks are designed for Google Colab.

1. Download or clone this repository.
2. Open the notebooks in Google Colab in numerical order.
3. For Notebook 1, the archived MATPOWER bus results are included as a fallback. To use the external original bus results CSV, upload a copy named `MATPOWER_Bus_Results.csv`.
4. For Notebook 2, upload the three modified MATPOWER CSV files into `/content/sample_data/`.
5. For Notebook 3, upload the original NASA POWER weather CSV into `/content/`.
6. For Notebook 4, upload `IEEE14_Renewable_OPF_Scenarios.csv` from the Notebook 3 outputs into `/content/`.
7. Run all cells in sequence.

## Limitations

The study uses the IEEE 14-bus benchmark with assumed thermal rating configurations and fixed system demand. The results represent steady-state operating conditions and should not be interpreted as universal renewable penetration limits for real power systems.

## Authors

- Reem Aldamen
- Lina Chafia
- Dr. Mohamed Ali Shehata

Department of Electrical and Computer Engineering  
College of Engineering  
Effat University, Jeddah, Saudi Arabia
