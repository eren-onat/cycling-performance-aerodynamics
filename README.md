
# Modeling Cycling Performance and Aerodynamic Drag

**PHYS 441 — Modeling and Simulation**

## Project Overview

This project investigates how power output and aerodynamic
drag affect cycling performance over a 20 km course.

A numerical model was developed in Python to simulate
a cyclist's velocity and position over time. The model
accounts for propulsion, aerodynamic drag, and rolling
resistance.

The main goal is to understand how changes in power
output and aerodynamic drag area (CdA) affect average
speed and completion time.

## Mathematical Model

The cyclist's motion is modeled using Newton's
second law:

$$
m\frac{dv}{dt}
=
\frac{\eta P}{v}
-
\frac{1}{2}\rho C_dA v^2
-
C_{rr}mg
$$

The position is calculated using:

$$
\frac{dx}{dt}=v
$$

The model assumes a flat road, no wind, constant
power output, and constant environmental conditions.

## Computational Methods

The simulation uses:

- Python for implementation
- NumPy for numerical calculations
- SciPy `solve_ivp` for solving differential equations
- SciPy `brentq` for calculating steady-state velocity
- Matplotlib for generating figures

A terminal event stops the simulation when the cyclist
reaches 20 km.

## Investigations

The project includes:

1. A baseline 20 km simulation at 220 W
2. Verification of initial acceleration
3. Steady-state velocity verification
4. Numerical convergence testing
5. Power output comparisons from 180 W to 260 W
6. Aerodynamic drag area comparisons
7. Reynolds number calculations
8. A comparison of drag exponents of 2.0 and 1.7

The alternative drag-exponent models are normalized
to produce the same drag force at a reference
velocity of 10 m/s.

## Key Results

For the baseline simulation:

- Power output: 220 W
- CdA: 0.26 m²
- Course distance: 20 km
- Completion time: approximately 32.95 minutes
- Average speed: approximately 36.42 km/h

Increasing power from 180 W to 260 W reduced
completion time from 35.64 to 30.90 minutes.

Reducing CdA from 0.30 to 0.22 m² at 220 W
saved approximately 3 minutes.

Changing the drag exponent from 2.0 to 1.7
produced a completion-time difference of
approximately 2.63 seconds.

These results demonstrate how numerical simulation
can be used to investigate cycling performance
under controlled conditions.

## Repository Structure

```text
cycling-performance-aerodynamics/
├── notebooks/
│   └── cycling_dynamics.ipynb
├── .gitignore
├── README.md
└── requirements.txt
```

## Reproducing the Results

The project was developed using Python 3.15.2.

1. Clone or download this repository.
2. Open the repository folder in VS Code.
3. Create and activate a Python virtual environment.
4. Install the required packages.
5. Open the notebook and select the environment
   as the Jupyter kernel.
6. Restart the kernel and run all cells.

On Windows using Command Prompt, run these commands
from the repository root:

```cmd
python -m venv .venv
.venv\Scripts\activate.bat
python -m pip install -r requirements.txt
```

Then open:

`notebooks/cycling_dynamics.ipynb`

All simulation parameters are defined in the
notebook. No external datasets are required.

## Limitations

The simulation assumes constant power, flat terrain,
no wind, and constant aerodynamic parameters.

These assumptions make controlled comparisons
possible, but the predicted times should not
be interpreted as exact real-world race results.

## References

Scientific references, numerical method documentation,
and acknowledgments are included in the notebook.
