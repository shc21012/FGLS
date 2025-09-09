# FGLS Estimation (Bai–Choi–Liao, 2021)

This repository provides a NumPy/SciPy implementation of the **feasible generalized least squares (FGLS)** estimator robust to **heteroskedasticity,**, **cross-sectional** and **serial** correlations, following:

> Bai, J., S. Choi, and Y. Liao (2021). *Feasible generalized least squares for panel data with cross-sectional and serial correlations.* Empirical Economics.

## Contents
- `fgls_estimation.ipynb` — self-contained Jupyter Notebook with:
  - Full implementation of the estimator
  - Explanations of each step
  - Replication of the **Wolfers (2006)** empirical study

## Installation
Requirements:
- Python 3.9+
- NumPy
- SciPy

Install with:
```bash
pip install numpy scipy
```

## Usage
Open the notebook and run all cells. The main entry point is:
```python
bhat, se, diagnostics = fgls(BigX, BigY, N, T, K_df=None)
```

### Data layout
- Stack panel data by **time within cross-section** (Fortran/column-major).
- `BigX` shape: `(N*T, K)`  
- `BigY` shape: `(N*T,)`

### Degrees of freedom (`K_df`)
- If you demeaned for fixed effects, set `K_df = K` (number of regressors after demeaning).
- If you used explicit dummy variables (e.g., in Wolfers replication), set `K_df` manually (8 without state-specific trends, 55 with trends).

## Empirical Study (Wolfers, 2006)
The notebook includes a replication cell for the Wolfers (2006) study:
- Place `div.mat` in the repo root. The file must contain variable `div`.
- Default slices: regressors in columns 3:91 (no state-specific linear trends). If including trends (e.g., columns up to 138), adjust slices and set `K_df=55`.
- We follow **dummy variable regression**, as in the original paper.

## Notes
- Covariance construction applies the **Bartlett kernel** across time lags and **soft-thresholding** in diagonal/off-diagonal covariance blocks.
- Bandwidth follows Newey–West (1994): `L = round(4 * (T/100)^(2/9))`.

## Citation
If you use this code, please cite the following paper:
Bai, J., S. Choi, and Y. Liao (2021). *Feasible generalized least squares for panel data with cross-sectional and serial correlations.* Empirical Economics.

## Contact
For questions or comments, please contact:  
sung_hoon.choi@uconn.edu

