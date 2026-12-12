# Replication package: Private gardens and the household costs of urban greening

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25133478.svg)](https://doi.org/10.5281/zenodo.25133478)

Marianne Zandersen, Adam Szczęsny, Mikołaj Czajkowski (2026). Submitted to *Ecological Economics*.

Files in this repository:

- `Gardens_replication_package.zip` - data, estimation code, stored results and tables (structure below).
- `Gardens_online_appendix.pdf` - online appendix (Appendix A, Tables A1–A6).

## Contents of the zip file

| Path | What it is |
|---|---|
| `data/Data_Gardens12.mat` | Estimation data, one row per alternative (473 + 47 duplicated pilot records x 12 choice tasks x 3 alternatives = 18,720 rows). Only the variables used by the code are included. |
| `data/Gardens_design_and_codebook.xlsx` | Attribute levels and design codes, experimental design, design syntax, variable descriptions and codebook of the covariates. |
| `gardens_paths.m` | Paths (expects `data/`, `toolboxes/DCE`, `toolboxes/Tools`, `output/`). |
| `gardens_data.m` | Builds the estimation input, including the data corrections documented in its header (status quo coding, pilot subsidy shares, duplicated pilot records). |
| `gardens_jobs.m` | Definition of every model (job id, specification, starting values, number of draws). |
| `gardens_job.m` | Estimates one job: `gardens_job('<id>')` writes `output/jobs/<id>/results.mat`. |
| `gardens_lc_multistart.m`, `gardens_lc_start.m` | Latent class models with multiple random starts. |
| `collect_gardens.m` | Builds all tables (`output/tables/*.csv`) and `output/tables/gardens_results_summary.md` from the job results. |
| `gardens_preference_shares.py` | Shares of households favouring each intervention (Appendix Table A6) from the stored RP-MXL results. |
| `output/tables/` | Tables as used in the paper (Table 2: `table2_rpmxl_nc.csv`; Table 3: `table3_lc2_nc.csv`; thresholds: `rpmxl_thresholds_nc.csv`; appendix tables and robustness checks). |
| `output/jobs/{mxl_nc_R32768_b,lc2_nc}/results.mat` | Stored estimates of the two main models (Tables 2 and 3). |

## Software

- MATLAB R2026b (26.2.0) with the Optimization Toolbox and the Statistics and Machine Learning Toolbox; Parallel Computing Toolbox optional (latent class starts run in `parfor`).
- DCE estimation package and Tools, pinned commits (`toolboxes/VERSIONS.txt`). Place them in `toolboxes/` before running:

```
git clone https://github.com/czaj/DCE.git toolboxes/DCE   && git -C toolboxes/DCE checkout d4510b643aa4519aa3175e9dca780a4171e3ae11
git clone https://github.com/czaj/Tools.git toolboxes/Tools && git -C toolboxes/Tools checkout 0e38cdd2ea346e59459e90721b3c9ea9d1c3c9d1
```

- Python 3 with NumPy, SciPy and h5py for `gardens_preference_shares.py`.

## Reproducing the results

1. In MATLAB, from this folder: `J = gardens_jobs()` lists all job ids. Run `gardens_job(id)` for each job in the listed order. Some RP-MXL jobs start from earlier solutions (`best:`, `perturb:` in `gardens_jobs.m`), so the order matters. The main models are `mxl_nc_R32768_b` (Table 2) and `lc2_nc` (Table 3). RP-MXL models use 32,768 scrambled Sobol draws and take several hours each; the full-covariance RP-MXL has several local optima, which is why several starts are estimated.
2. `collect_gardens` rebuilds all tables in `output/tables/`.
3. `python gardens_preference_shares.py` rebuilds Appendix Table A6 from the stored results.

Standard errors come from the inverse of the observed Hessian (`RobustStd = 0`). Costs are in 2013 DKK, as shown to respondents.

## How to cite

Marianne Zandersen, Adam Szczęsny, Mikołaj Czajkowski. *Replication package for Private gardens and the household costs of urban greening*. Zenodo, [doi:10.5281/zenodo.25133478](https://doi.org/10.5281/zenodo.25133478). Source code: [czaj/gardens-replication](https://github.com/czaj/gardens-replication). This DOI covers all versions and resolves to the latest one; the DOI of each release is listed on its Zenodo page. Cite the release you used, or give the commit permalink if you used code between releases.

For the empirical results, cite Marianne Zandersen, Adam Szczęsny and Mikołaj Czajkowski (2026), *Private gardens and the household costs of urban greening*, manuscript. For replication, also cite this repository and record the commit used. The mixed logit and latent class implementations are documented in [DCE](https://github.com/czaj/DCE).

Contact: Mikołaj Czajkowski, University of Warsaw, mc@uw.edu.pl.
