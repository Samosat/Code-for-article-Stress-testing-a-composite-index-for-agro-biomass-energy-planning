Code and data for the manuscript
"Stress-testing a composite index for agro-biomass energy planning: rank robustness across data, normalisation, aggregation and weighting choices in Armenia" (International Journal of Sustainable Energy Planning and Management)

====================================================================================================
This folder reproduces every number, table value and figure of the manuscript and the supplementary material.

code/
  armenia_data.py   national input data and the priors of the engine, with source comments (Armstat, PSRC, Tax Code of the Republic of Armenia, Rocha-Meneses et al. 2019, UNDP/GEF, IPCC, Central Bank of Armenia, ...)
  fx_cba_rates_2026.json   the 23 daily official AMD/USD rates (5 Oct - 4 Nov 2026) behind the base rate of AMD 361 per USD (record of the source;
                    armenia_data.py carries the rounded value)
  engine.py         resource-and-cost engine: residue cascade, marz-level catchment logistics, plant cash flows (NPV, IRR), household parity prices of the
                    incumbent fuels and greenhouse-gas balances; imported by model.py (no main program of its own)
  model.py          ABIAM composite-index model: six options, twelve indicators in four modules, Monte Carlo (n = 6,000 joint draws, seed 20261112 = 20261101 + 11),
                    multiverse of normalisation x aggregation x weighting choices (175 variants, 300 draws each), SMAA, rank-variance decomposition,
                    leave-one-out tests, Spearman correlations and the non-compensatory decision gate; the option-specific priors are in PRI_OPT
  extra_analyses.py additional statistics from the saved arrays: goalpost perturbation (5,000 replications, seed 20261120), threshold sensitivity of the gate
                    (27 combinations), probabilities of the top-three set, pairwise outranking and effective weights
  make_figures.py   Figures 1-5 and Supplementary Figures S1-S2;  figstyle.py = common plotting style
  requirements.txt  library versions used
results/            outputs as used in the paper (results.json; results_extra.json; mc_arrays.npz)
figures/            figures as produced by the scripts (the Figure_N files in 03_Figures are copies with the names Figure_1 ... Figure_5)

How to run (from inside the code folder; keep code/, results/ and figures/ side by side: the scripts use the relative paths ../results and ../figures)
  pip install -r requirements.txt
  python model.py            # a few seconds; rewrites ../results/results.json and ../results/mc_arrays.npz
  python extra_analyses.py   # a few seconds; reads those two files and rewrites ../results/results_extra.json
  python make_figures.py     # several seconds; rewrites ../figures/Fig1 ... Fig5 and FigS1, FigS2 (.png .pdf .svg)

Reproducibility
  Seeds are fixed in the code. With Python 3.13.18, NumPy 2.5.3, SciPy 1.18.1 and Matplotlib 3.11.2 the shipped results
  and figures are reproduced exactly (07_Quality_checks/Reproducibility_check.txt). Other library versions may change the random
  streams of some distributions and therefore later decimals; regenerate the manuscript numbers if you change versions.

License

This project uses a dual-licensing structure:

Code: Licensed under the MIT
Documentation, Data & Content: Licensed under the CC BY 4.0
