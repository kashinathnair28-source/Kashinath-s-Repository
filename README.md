# PM2.5 Source Identification in Pune using Positive Matrix Factorization (PMF)

![Status](https://img.shields.io/badge/Status-Analysis%20In%20Progress-yellow)
![Language](https://img.shields.io/badge/Language-Python%20%7C%20R-blue)
![Tool](https://img.shields.io/badge/PMF%20Tool-EPA%20PMF%205.0-green)
![Region](https://img.shields.io/badge/Study%20Area-Pune%2C%20India-orange)

## Overview

This project investigates the sources of fine particulate matter (PM2.5) in Pune, Maharashtra using **Positive Matrix Factorization (PMF)** — a receptor-based source apportionment technique developed by the U.S. Environmental Protection Agency.

Pune faces significant air quality challenges due to rapid urbanization, heavy traffic, industrial activity, and construction. Understanding *where* PM2.5 comes from is critical for designing targeted pollution control strategies and informing public health policy.

---

## Objectives

- Quantify PM2.5 concentrations and chemical composition in Pune's ambient air
- Apply EPA PMF 5.0 to resolve distinct pollution source profiles
- Estimate the contribution (%) of each source to total PM2.5 mass
- Identify dominant sources such as vehicular emissions, road dust, biomass burning, industrial emissions, and secondary aerosols

---

## Methodology

### Data Collection
- Ambient PM2.5 samples collected at monitoring site(s) in Pune
- Chemical speciation: elemental carbon (EC), organic carbon (OC), major ions (SO₄²⁻, NO₃⁻, NH₄⁺), trace metals (Fe, Zn, Cu, Pb, etc.)

### Source Apportionment Workflow

```
Raw Chemical Data
       │
       ▼
Data Quality Check (Python)
  - Missing value treatment
  - Below-detection-limit handling
  - Signal-to-noise ratio assessment
       │
       ▼
EPA PMF 5.0
  - Factor number selection (3–8 factors tested)
  - Bootstrap & displacement error estimation
  - Factor profile interpretation
       │
       ▼
Post-Processing & Visualization (Python / R)
  - Source contribution time series
  - Factor profile plots
  - Conditional Probability Function (CPF) analysis
  - Seasonal variation analysis
```

---

## Repository Structure

```
pm25-pune-pmf/
│
├── data/
│   ├── raw/                    # Raw measurement data (anonymized)
│   ├── processed/              # Cleaned and formatted input for PMF
│   └── pmf_inputs/             # Concentration & uncertainty files for EPA PMF 5.0
│
├── pmf_outputs/
│   ├── factor_profiles/        # PMF-resolved source profiles
│   ├── contributions/          # Time-series source contributions
│   └── diagnostics/            # Q values, residuals, bootstrap results
│
├── scripts/
│   ├── python/
│   │   ├── data_preprocessing.py     # QA/QC, MDL handling, S/N ratio
│   │   ├── uncertainty_estimation.py # PMF uncertainty input generation
│   │   ├── cpf_analysis.py           # Conditional Probability Function
│   │   └── visualizations.py         # Plots and figures
│   └── r/
│       ├── source_profiles.R         # Factor profile visualization
│       ├── seasonal_analysis.R       # Seasonal contribution trends
│       └── correlation_analysis.R    # Inter-species correlations
│
├── figures/
│   ├── factor_profiles/        # Source profile bar charts
│   ├── contributions/          # Pie charts, time series
│   └── cpf/                    # Wind-direction based CPF plots
│
├── docs/
│   ├── methodology.md          # Detailed methodology notes
│   ├── species_descriptions.md # Chemical species and their source tracers
│   └── pmf_settings.md         # EPA PMF 5.0 run settings and rationale
│
├── requirements.txt            # Python dependencies
├── environment.yml             # Conda environment file
├── .gitignore
└── README.md
```

---

## Tools & Technologies

| Category | Tool / Library |
|---|---|
| PMF Modeling | EPA PMF 5.0 |
| Data Processing | Python (pandas, numpy, scipy) |
| Visualization | Python (matplotlib, seaborn), R (ggplot2) |
| Wind Analysis | R (openair), Python (windrose) |
| Statistics | R (corrplot, FactoMineR) |

---

## Key Outputs (In Progress)

- [ ] Resolved factor profiles for Pune PM2.5 sources
- [ ] Source contribution estimates (% and µg/m³)
- [ ] Seasonal variation in source contributions
- [ ] CPF plots showing probable geographic origin of each source
- [ ] Summary report of findings

---

## Preliminary Source Categories (Expected)

Based on Pune's pollution landscape and prior literature, the following sources are expected to be identified:

1. **Vehicular Emissions** — High EC, OC, elemental tracers (Zn, Cu, Pb)
2. **Road/Soil Dust** — Crustal elements (Fe, Al, Si, Ca)
3. **Biomass Burning** — Elevated K⁺, OC
4. **Secondary Aerosols** — SO₄²⁻, NO₃⁻, NH₄⁺
5. **Industrial Emissions** — Heavy metals, specific trace elements
6. **Construction Dust** — Ca, Si, coarse-fraction tracers

---

## Getting Started

### Prerequisites

```bash
# Python environment
pip install -r requirements.txt

# Or using conda
conda env create -f environment.yml
conda activate pm25-pune
```

### Running the Preprocessing Scripts

```bash
# Step 1: Data quality check and preprocessing
python scripts/python/data_preprocessing.py

# Step 2: Generate PMF-ready input files
python scripts/python/uncertainty_estimation.py

# Step 3: Run EPA PMF 5.0 (GUI-based, see docs/pmf_settings.md)

# Step 4: Post-processing and visualization
python scripts/python/visualizations.py
```

---

## Data

Raw monitoring data is sourced from [specify your data source — e.g., SAFAR, CPCB, own field sampling]. Processed datasets used for PMF modeling are available in `data/pmf_inputs/`.

> **Note:** If raw data contains sensitive or proprietary information, only aggregated/processed versions are shared in this repository.

---

## References

- Paatero, P., & Tapper, U. (1994). Positive matrix factorization: A non-negative factor model with optimal utilization of error estimates of data values. *Environmetrics*, 5(2), 111–126.
- U.S. EPA (2014). *EPA Positive Matrix Factorization (PMF) 5.0 Fundamentals and User Guide*. EPA/600/R-14/108.
- Kumar, A., et al. (2016). Source apportionment of PM2.5 in Delhi, India using PMF model. *Atmospheric Pollution Research*.

---

## Author

**[Kashinath_J_Nair]**
[SSI]
Pune, Maharashtra, India

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## Acknowledgements

[Optional: Add any funding sources, collaborators, or data providers here]
