# Lid_Driven_Cavity
FVM solver using SIMPLE for Lid Driven Cavity Problem
# 2D Incompressible Lid-Driven Cavity Solver (FVM + SIMPLE)

A from-scratch Python CFD solver for steady 2D incompressible lid-driven cavity flow using the Finite Volume Method (FVM), a staggered MAC grid, first-order upwind convection (UDS), and the SIMPLE algorithm with Red-Black SOR pressure correction.

![Velocity Contours and Vectors at Re=100](assets/contour_vectors_re100.png)

## Validation Highlights (Re = 100, 64×64)
Validated against **Ghia et al. (1982)** along the vertical ($x = 0.5$) and horizontal ($y = 0.5$) centerlines:
- **u-velocity RMSE:** `0.0095`
- **v-velocity RMSE:** `0.0068`

![Centerline Validation](assets/validation_centerlines.png)

## Quickstart
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

python scripts/run_solver.py --config configs/re100_64x64.json
python scripts/validate_ghia.py --data data/ghia_1982_re100.csv
pytest
