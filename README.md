# Architecture-Constrained Neural Lyapunov Functions for Stability Region Certification

**Ming Xiao and Zhe Wu**  
Department of Chemical and Biomolecular Engineering, National University of Singapore

Research notebooks and the [technical supplement](8503_Architecture_Constrained__Technical%20Supplement.pdf) for learning neural Lyapunov functions and studying stability regions of nonlinear systems with known or learned dynamics.

## Overview

The paper connects finite-sample learning with continuous-region stability guarantees through three components:

- **Architecture constraints:** build quadratic and gradient bounds into the Lyapunov neural network (LNN), leaving the decrease condition to training.
- **Sample-to-region certification:** extend sample-wise decrease to local neighborhoods, then select a fully covered Lyapunov sublevel set.
- **Model-error transfer:** transfer a learned-model certificate to the true system under a valid error bound and a positive remaining decrease margin.

Bayesian optimization searches for LNN configurations with large identified regions. The benchmarks cover five nonlinear systems with state dimensions from two to nine.

## Release scope

This release contains the experimental notebooks and technical supplement accompanying the paper. The paper and supplement describe the theoretical statements, experimental settings, and reported results. The notebooks provide implementations for studying and extending the approach.

Dependency imports have been checked, but complete notebook runs have not been revalidated for this release.

## Repository contents

```text
.
├── README.md
├── AAAI_Code/
│   ├── VDP_case1.ipynb
│   ├── VDP_case2.ipynb
│   ├── PF_case1.ipynb
│   ├── PF_case2.ipynb
│   ├── CSTR_case1.ipynb
│   ├── CSTR_case2.ipynb
│   ├── 4D_case1.ipynb
│   ├── 4D_case2.ipynb
│   ├── 9D_case1.ipynb
│   ├── 9D_case2.ipynb
│   └── readme.txt
└── 8503_Architecture_Constrained__Technical Supplement.pdf
```

The supplement contains proofs, implementation details, additional experiments, and ablation studies. Standalone figure exports, when included alongside these files, are not required to run the notebooks.

## Benchmarks

Each system has two settings:

- **Case 1 — known dynamics:** compute the Lyapunov derivative using the specified system dynamics.
- **Case 2 — learned dynamics:** train or load a feedforward neural network (FNN) dynamics model, then train and evaluate an LNN using that model.

| System | State dimension | Known dynamics | Learned dynamics |
|---|---:|---|---|
| Van der Pol oscillator | 2 | [VDP_case1](AAAI_Code/VDP_case1.ipynb) | [VDP_case2](AAAI_Code/VDP_case2.ipynb) |
| Path-following system | 2 | [PF_case1](AAAI_Code/PF_case1.ipynb) | [PF_case2](AAAI_Code/PF_case2.ipynb) |
| Continuous stirred-tank reactor | 2 | [CSTR_case1](AAAI_Code/CSTR_case1.ipynb) | [CSTR_case2](AAAI_Code/CSTR_case2.ipynb) |
| Polynomial nonlinear system | 4 | [4D_case1](AAAI_Code/4D_case1.ipynb) | [4D_case2](AAAI_Code/4D_case2.ipynb) |
| Mixed nonlinear system | 9 | [9D_case1](AAAI_Code/9D_case1.ipynb) | [9D_case2](AAAI_Code/9D_case2.ipynb) |

Simulation data are generated from the system equations in the notebooks. No separate external dataset is required. The supplied implementations use CPU tensors and do not require CUDA.

## Environment and installation

The saved notebook metadata records **Python 3.8.10**. The following scientific-package versions passed an import-only check in a Python 3.8.10 environment:

| Package | Import-checked version |
|---|---|
| PyTorch | 2.4.1, CPU build |
| NumPy | 1.22.1 |
| SciPy | 1.10.1 |
| Matplotlib | 3.7.5 |
| scikit-learn | 1.3.2 |
| bayesian-optimization | 1.4.3 |

With Python 3.8 available, create an isolated environment from the repository root:

```bash
python3.8 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install \
  torch==2.4.1 numpy==1.22.1 scipy==1.10.1 \
  matplotlib==3.7.5 scikit-learn==1.3.2 \
  bayesian-optimization==1.4.3 notebook ipykernel
```

On Windows, activate the environment with `.venv\Scripts\activate` instead. The package list is a starting environment, not a fully locked or end-to-end validated reproducibility specification. The `bayesian-optimization` pin preserves the `bayes_opt.util.Colours` import used by several notebooks; compatibility with newer APIs has not been established.

## Running an experiment

Start with the known-dynamics Van der Pol notebook:

```bash
cd AAAI_Code
python -m notebook VDP_case1.ipynb
```

1. Select the Python kernel from the environment above.
2. Start a fresh kernel and execute the notebook from top to bottom. Each notebook is a separate experiment; it does not depend on another notebook's kernel state.
3. Review the state domain, training budget, sampling density, and Bayesian optimization settings before running long cells.
4. Inspect the printed diagnostics and plots. Saved figures are written relative to the notebook's working directory.

The notebooks contain system definitions, model construction, training, and benchmark-specific diagnostics. Outputs vary by notebook and can include region estimates, trajectories, decrease-condition checks, and optimization logs. Some cells perform long training sweeps or large sampled evaluations; the nine-dimensional example includes a million-state evaluation.

## Citation

```bibtex
@misc{xiao_architecture_constrained_lyapunov,
  title  = {Architecture-Constrained Neural Lyapunov Functions for Stability Region Certification},
  author = {Xiao, Ming and Wu, Zhe}
}
```

## Contact

For questions about the paper or code, contact **Zhe Wu** at [zhewu@nus.edu.sg](mailto:zhewu@nus.edu.sg).
