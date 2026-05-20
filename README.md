# Protein Folding Simulator

Protein folding simulation and AlphaFold comparison toolkit for fast, local structural experiments.

## Badges

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![NumPy](https://img.shields.io/badge/NumPy-Scientific%20stack-green)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![License](https://img.shields.io/badge/License-Unspecified-lightgrey)

## About

This project is for my Computational Biology course, it is a compact protein-folding demo built around a CA-trace model, Monte Carlo optimization, and AlphaFold-side validation. It is useful when you want a lightweight folding sandbox, a teaching tool for sampling-based optimization, or a quick way to compare a simulated structure against an AlphaFold reference.

What makes it interesting:

- The core engine is not a pretrained neural network. It is a physics-inspired search stack that combines simulated annealing, replica exchange, multi-scale refinement, and an adaptive strategy selector.
- The adaptive optimizer branches on sequence composition. Hydrophobic sequences get stronger collapse pressure, charged sequences get stronger electrostatic guidance, and mixed sequences use a balanced schedule.
- The scoring function is built from energy terms such as bond, angle, Lennard-Jones, hydrophobic, electrostatic, compactness, and secondary-structure-like components.
- AlphaFold comparison is done after folding by aligning CA coordinates and reporting RMSD, GDT-TS, TM-score, local accuracy, and coverage against the bundled database entries.
- Key parameters you can tune are temperature, cooling rate, number of Monte Carlo steps, move size, number of replicas, and swap interval. Those controls let you trade speed for exploration depth.

This project is best suited for:

- Students learning structure search and scoring
- Developers experimenting with heuristic folding workflows
- Users who want a local, inspectable alternative to black-box folding tools

## Math And Process

The folding engine works with a simplified CA-trace representation:

- Each residue is modeled as a single `CA` point in 3D space.
- The chain starts as an extended backbone with roughly constant spacing.
- Move proposals perturb the chain through local rotations, pivot moves, or small displacements.

At each step, the optimizer evaluates an energy function built from several terms:

- `bond`: keeps neighboring `CA` atoms near the target bond length
- `angle`: penalizes unrealistic backbone bends
- `lj`: approximates steric attraction and repulsion
- `hydro`: rewards hydrophobic collapse
- `elec`: models charge interactions
- `compact`: encourages a tighter fold
- `ss` and related terms: bias the chain toward protein-like geometry

The total score is the sum of the component energies:

```text
E_total = E_bond + E_angle + E_lj + E_hydro + E_elec + E_compact + E_ss + ...
```

Lower energy is better. The search is stochastic, so the model does not jump straight to one answer. Instead, it explores many nearby shapes and keeps improvements when they help.

### Acceptance Rule

The main optimizer uses a Metropolis-style rule:

```text
Delta E = E_new - E_old

If Delta E < 0, accept the move.
Otherwise, accept with probability:
P(accept) = exp(-Delta E / (k_B * T))
```

Where:

- `k_B` is the Boltzmann constant used by the simulator
- `T` is the current temperature

This is the core of simulated annealing. Early on, high temperature allows the chain to explore more freely. As temperature cools, the optimizer becomes stricter and settles into lower-energy structures.

### Cooling And Search

The process is intentionally simple:

1. Propose a structural move.
2. Reject it early if it breaks bond-length tolerance.
3. Compute the new energy.
4. Accept or reject the move using the temperature-based rule.
5. Lower the temperature.
6. Repeat until the step limit is reached or the system cools enough.

The other optimizers change the search schedule rather than the underlying idea:

- `ReplicaExchange` runs multiple replicas at different temperatures and swaps them periodically.
- `MultiScaleOptimizer` does coarse, medium, and fine passes.
- `AdaptiveOptimizer` inspects sequence composition first, then changes the energy weights and schedule to match the residue mix.

### AlphaFold Comparison

After folding, the predicted CA coordinates are compared with AlphaFold reference structures from the bundled database. The comparison uses alignment first, then reports:

- RMSD for average coordinate deviation
- GDT-TS for threshold-based structural similarity
- TM-score for fold-level agreement
- Local accuracy for short-window agreement
- Coverage for length overlap

That makes the workflow easy to interpret: the optimizer searches for a low-energy fold, and the AlphaFold comparison tells you how close that fold is to a known reference.

## Prerequisites

- Python 3.10 or newer
- `pip`
- Optional: PyMOL for external structure viewing

## Installation

1. Create and activate a virtual environment.

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

2. Install the dependencies.

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

3. Run the package entry point once to confirm the module loads.

```powershell
python -m compbio_fp --help
```

## Usage

### Command-line simulation

Run a folding simulation for a custom amino-acid sequence.

```powershell
python -m compbio_fp --sequence ACDEFGHIKLMNPQR --steps 1500 --temp 300
```

Useful flags:

```powershell
python -m compbio_fp --sequence ACDEFGHIKLMNPQR --steps 2000 --temp 350 --step-size 0.4
python -m compbio_fp --sequence ACDEFGHIKLMNPQR --steps 2000 --no-plot
python -m compbio_fp --sequence ACDEFGHIKLMNPQR --steps 2000 --save-animation output/folding_run
python -m compbio_fp --sequence ACDEFGHIKLMNPQR --steps 2000 --sidechains
python -m compbio_fp --sequence ACDEFGHIKLMNPQR --uniprot P62945
```

### GUI

Launch the desktop interface from the repository root.

```powershell
python gui_main.py
```

The GUI lets you:

- Enter a custom sequence or pick a bundled database sequence
- Switch between optimizers
- Run a single fold or compare all optimizers
- Visualize structure, energy, RMSD, temperature, and AlphaFold matrices
- Export and inspect the resulting structure in PyMOL if installed

## Contributing

Issues and pull requests are welcome.

- Open an issue for bugs, missing features, or unclear behavior.
- Submit a PR with a focused change and a short explanation of what it improves.
- You may copy, adapt, and reuse the code for your own experiments unless a future license file says otherwise.

## License

No license file is currently included in this repository. If you plan to publish or redistribute it, add a `LICENSE` file first.
