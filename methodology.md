# Methodology: PM2.5 Source Apportionment using EPA PMF 5.0

## 1. Introduction to Receptor Modeling

Receptor models work backwards from measured chemical concentrations at a monitoring site ("receptor") to estimate how much each pollution source contributed. Unlike dispersion models (which simulate forward from source to receptor), receptor models are data-driven and do not require detailed emissions inventories.

**Positive Matrix Factorization (PMF)** is a multivariate factor analysis technique that decomposes a data matrix **X** into two non-negative matrices:

```
X = G × F + E
```

Where:
- **X** = measured species concentration matrix (samples × species)
- **G** = source contribution matrix (samples × factors)
- **F** = source profile matrix (factors × species)
- **E** = residual matrix

PMF minimizes the objective function **Q**:

```
Q = Σ [ (x_ij - Σ g_ik × f_kj) / u_ij ]²
```

Where `u_ij` is the uncertainty of measurement `x_ij`.

---

## 2. Data Preparation

### 2.1 Chemical Species Selection

Species selected for PMF analysis should:
- Have sufficient variability (not dominated by noise)
- Be measured consistently across all samples
- Have known source associations (tracer species)

Typical species included for Pune PM2.5 analysis:

| Category | Species |
|---|---|
| Carbonaceous | EC, OC |
| Major Ions | SO₄²⁻, NO₃⁻, Cl⁻, Na⁺, K⁺, Ca²⁺, Mg²⁺, NH₄⁺ |
| Trace Metals | Fe, Zn, Cu, Pb, Mn, Ni, Cr, As, Se, Ti, Al |
| Mass | PM2.5 total mass |

### 2.2 Handling Missing Values and Below-Detection-Limit (BDL) Data

EPA PMF 5.0 recommends:

- **Missing values**: Replace with species median; set uncertainty to 4× the median
- **BDL values**: Replace with ½ MDL (Method Detection Limit); set uncertainty to 5/6 × MDL

```python
# Example Python implementation
def handle_bdl(concentration, mdl):
    if concentration < mdl:
        return mdl / 2, (5/6) * mdl   # (value, uncertainty)
    return concentration, None  # uncertainty calculated separately
```

### 2.3 Uncertainty Estimation

For values above detection limits, uncertainty is calculated as:

```
u_ij = sqrt( (fraction_uncertainty × c_ij)² + MDL² )
```

Where `fraction_uncertainty` is typically 10–20% depending on species and analytical method.

### 2.4 Signal-to-Noise (S/N) Ratio Assessment

PMF categorizes species based on S/N:

| S/N | PMF Category | Action |
|---|---|---|
| > 2.0 | "Strong" | Include normally |
| 0.5 – 2.0 | "Weak" | Downweight (3× uncertainty) |
| < 0.5 | "Bad" | Exclude |

---

## 3. EPA PMF 5.0 Model Configuration

### 3.1 Factor Number Selection

PMF is run with varying numbers of factors (typically 3–8). The optimal number is selected based on:

1. **Q/Q_expected ratio**: Should be close to 1.0 for optimal fit
2. **Physically meaningful profiles**: Each factor should correspond to a recognizable source
3. **Bootstrap reproducibility**: Factors should be robust across runs
4. **Residual analysis**: Scaled residuals should be normally distributed

### 3.2 Rotational Ambiguity and FPEAK

PMF solutions are not unique — many mathematically equivalent rotations exist. The `FPEAK` parameter (ranging from -1 to +1) controls rotation:

- **FPEAK = 0**: Default, no imposed rotation
- **FPEAK > 0**: Pushes mass towards G matrix (sparser profiles)
- **FPEAK < 0**: Pushes mass towards F matrix (sparser contributions)

FPEAK is selected based on the rotation that yields the most physically interpretable profiles while maintaining acceptable Q values.

### 3.3 Error Estimation

Three error estimation methods are used:

1. **Bootstrap (BS)**: Randomly resamples rows with replacement (100+ runs); identifies factor mapping and variation
2. **Displacement (DISP)**: Systematically displaces each element of F to find acceptable Q increase bounds
3. **Bootstrap + Displacement (BS-DISP)**: Combined approach, most robust

---

## 4. Source Profile Interpretation

Resolved PMF factors are interpreted as pollution sources based on:

### Tracer Species Associations

| Source | Key Tracer Species |
|---|---|
| Vehicular Emissions | EC, OC, Zn, Cu, Pb, NO₃⁻ |
| Road/Soil Dust | Fe, Al, Ca, Si, Ti (crustal elements) |
| Biomass Burning | K⁺, OC, Cl⁻ |
| Secondary Sulfate | SO₄²⁻, NH₄⁺, Se |
| Secondary Nitrate | NO₃⁻, NH₄⁺ |
| Industrial | Mn, Cr, Ni, As, specific heavy metals |
| Sea Salt (if applicable) | Na⁺, Cl⁻, Mg²⁺ |
| Construction Dust | Ca²⁺, Si, coarse fraction |

### Source Profile Diagnostics

- **Factor profile plots**: Bar charts showing species % in each factor
- **Inter-factor correlations**: Should be low for well-separated factors
- **Mass reconstruction**: Sum of factor contributions should equal measured PM2.5 mass

---

## 5. Post-Processing Analysis

### 5.1 Conditional Probability Function (CPF)

CPF combines source contribution time series with wind direction data to identify probable geographic locations of sources:

```
CPF(Δθ) = m_Δθ / n_Δθ
```

Where:
- `m_Δθ` = number of samples from wind sector Δθ where contribution exceeds the 75th percentile
- `n_Δθ` = total samples from wind sector Δθ

CPF plots visually highlight dominant wind directions for each source, aiding in geographic attribution.

### 5.2 Seasonal Analysis

Source contributions are aggregated by season to understand temporal patterns:

| Season | Months |
|---|---|
| Winter | December – February |
| Pre-Monsoon | March – May |
| Monsoon | June – September |
| Post-Monsoon | October – November |

### 5.3 Source Contribution Time Series

Daily/hourly source contributions (µg/m³) are plotted to identify:
- Episodic pollution events
- Day-of-week patterns (traffic vs. industrial)
- Festival-related spikes (e.g., Diwali — fireworks contribution)

---

## 6. Quality Assurance

- [ ] Mass balance check: reconstructed mass ≥ 80% of measured PM2.5
- [ ] Residual distribution: scaled residuals within ±3 for all species
- [ ] Bootstrap factor mapping: each factor maps clearly in ≥ 80% of BS runs
- [ ] Q/Q_expected: within 1.5–2× of theoretical value
- [ ] No single species dominates more than one factor (unless physically justified)

---

## 7. Limitations

- PMF assumes source profiles are constant over the study period
- Collinear sources (e.g., secondary sulfate and secondary nitrate) may be difficult to separate
- Limited by available chemical species — unmeasured tracers may reduce source resolution
- Wind data resolution affects CPF analysis accuracy

---

## References

- Paatero, P. (1997). Least squares formulation of robust non-negative factor analysis. *Chemometrics and Intelligent Laboratory Systems*, 37(1), 23–35.
- Brown, S. G., et al. (2015). Receptor modeling fundamentals, applications and limitations. *AWMA Receptor Modeling Specialty Conference.*
- U.S. EPA PMF 5.0 User Guide: https://www.epa.gov/air-research/positive-matrix-factorization-model-environmental-data-analyses
