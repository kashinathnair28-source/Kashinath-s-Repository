# EPA PMF 5.0 Run Settings and Rationale

## Software Information

- **Software**: EPA Positive Matrix Factorization Model v5.0
- **Developer**: U.S. Environmental Protection Agency
- **Download**: https://www.epa.gov/air-research/positive-matrix-factorization-model-environmental-data-analyses

---

## Input Files

| File | Description |
|---|---|
| `concentration_file.csv` | Species concentrations (rows = samples, columns = species) |
| `uncertainty_file.csv` | Corresponding uncertainties (same dimensions) |

Both files are located in `data/pmf_inputs/`.

---

## Base Run Settings

| Parameter | Value | Rationale |
|---|---|---|
| Number of factors | [3–7, to be finalized] | Tested iteratively; selected based on Q/Q_expected and physical interpretability |
| Number of runs | 20 | Recommended minimum for stable convergence |
| Seed | Fixed (e.g., 19) | Reproducibility |
| FPEAK | 0 (default) | Adjusted if profiles lack physical clarity |
| Robust mode | Yes | Downweights outliers via iterative reweighting |

---

## Species Categories Used

Update this table after finalizing S/N assessment:

| Species | S/N Ratio | Category |
|---|---|---|
| EC | > 2.0 | Strong |
| OC | > 2.0 | Strong |
| SO₄²⁻ | > 2.0 | Strong |
| NO₃⁻ | > 2.0 | Strong |
| K⁺ | > 2.0 | Strong |
| Fe | > 2.0 | Strong |
| Zn | [TBD] | [TBD] |
| Pb | [TBD] | [TBD] |
| ... | ... | ... |

---

## Error Estimation Settings

| Method | Runs | Settings |
|---|---|---|
| Bootstrap (BS) | 100 | Block size = 1, mapping threshold = 0.6 |
| Displacement (DISP) | — | dQ levels: 0.5, 1, 2, 4 |
| BS-DISP | 100 | Combined method |

---

## Factor Selection Rationale

Document your final factor number selection here after analysis:

**Selected number of factors**: [TBD]

**Rationale**:
- Q/Q_expected at N factors: [value]
- All factors are physically interpretable
- Bootstrap shows stable factor mapping (> 80% mapping rate)
- Additional factors beyond N result in factor splitting without new physical meaning

---

## Notes on FPEAK Exploration

| FPEAK | Q value | Notes |
|---|---|---|
| -1.0 | [TBD] | |
| -0.5 | [TBD] | |
| 0.0 | [TBD] | Default |
| +0.5 | [TBD] | |
| +1.0 | [TBD] | |

**Selected FPEAK**: [TBD] — [reason]
