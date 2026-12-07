# Robust Satisficing for Secure Dispatch

This package accompanies *Robust Satisficing for Secure Dispatch with Optimal Load Shedding under Wind and Demand Uncertainty*, by Minxin Shu, Wei Liu, Feiyu Chen, and Bo Yu. The archive contains the Julia and Python code, pinned dependencies, experiment settings, and final numerical results. Unzip it and upload its contents to the GitHub repository, keeping the directory structure.

## Verify and reproduce the reported results

Run these commands from the extracted directory. The recorded environment uses Julia 1.12.1 and Python 3.13.

    julia --project=experiment_code -e "using Pkg; Pkg.instantiate()"
    julia --project=experiment_code examples/run_rbts_state.jl
    python scripts/export_benchmarks.py
    python -m pip install -r requirements.txt
    python scripts/generate_figures.py

The saved RBTS example solves one high-net-load state and checks the fragility objectives and risk residual against its recorded certificate. The export script checks the final result file, sampling protocol, fixed-reserve settings, and production replay code before exporting the 22 system–model rows. The figure script regenerates the violation and Monte Carlo precision plots from the supplied numerical inputs.

## Package contents

| Path | Contents |
| --- | --- |
| experiment_code/ | Dispatch models, comparison methods, calibration, state sampling, common-state replay, and numerical verification |
| examples/ | One self-contained RBTS operating state and its solver example |
| results/final_results.json | Final metrics, paired comparisons, sample identifiers, and Monte Carlo precision statistics |
| results/benchmark_results.csv | Results for the two test systems and eleven model or control configurations |
| results/plot_data/ | Numerical inputs for the two result plots |
| results/provenance/ | Frozen protocol, replay code checksums, and final reserve calibration results |

## Evaluation samples

| Reported sample | RBTS | RTS79 |
| --- | ---: | ---: |
| Common accepted high-net-load states | 1,500 | 3,000 |
| Common accepted full-period states | 2,500 | 3,000 |
| Original unfiltered full-period draws for EDNS, LOLP, and EUE | 2,500 | 3,000 |
| Draws used for the reported Monte Carlo precision check | 2,500 | 4,000 |

The common accepted samples use identical state identifiers for all comparison models and the unsmoothed control. The full-period EDNS, LOLP, and EUE estimates use the original unfiltered draws and the shared actual-state implementation rule. The final RBTS full-period extension is incorporated in the supplied final results.

## Input data and source publications

| Input | Source publication | Data access |
| --- | --- | --- |
| Roy Billinton Test System (RBTS) network and load | [Billinton et al., “A reliability test system for educational purposes—Basic data,” IEEE Transactions on Power Systems, 1989](https://doi.org/10.1109/59.32623) | The case and hourly load files are available in [CompositeSystems.jl v0.1.0](https://github.com/JosifFP/CompositeSystems.jl/tree/v0.1.0), under test/data/RBTS/. |
| IEEE Reliability Test System 1979 (RTS79) network and load | [IEEE Reliability Test System Task Force, “IEEE Reliability Test System,” IEEE Transactions on Power Apparatus and Systems, 1979](https://doi.org/10.1109/TPAS.1979.319398) | The case and hourly load files are available in [CompositeSystems.jl v0.1.0](https://github.com/JosifFP/CompositeSystems.jl/tree/v0.1.0), under test/data/RTS_79_A/. |
| 15-minute wind power observations | [Chen and Xu, “Solar and wind power data from the Chinese State Grid Renewable Energy Generation Forecasting Competition,” Scientific Data, 2022](https://doi.org/10.1038/s41597-022-01696-6) | [Figshare, data version 4](https://doi.org/10.6084/m9.figshare.17304221.v4). The RBTS experiment uses site 5. The RTS79 experiment uses sites 1–6. |

The software and case-data release is described by [Figueroa, Bubbar, and Young-Morris, Energies, 2024](https://doi.org/10.3390/en17205023).

A fresh full-batch run needs the prepared network cases, the input files obtained from these providers, and the original calibration and candidate-state workspace expected by the batch drivers. The saved-state example, results export, and figure regeneration run directly from this archive. The frozen result summary and its plotting inputs are included with the code.

