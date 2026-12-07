# Numerical methods in Python: ODEs, PDEs and root finding

Assignments and a group project I did at **AIMS Senegal** (African Institute for Mathematical Sciences, 2026-2027),
with detailed explanations. All the code is in Jupyter notebooks, already executed, so the results and
figures can be read directly on GitHub.

**Author:** Princilia DACI YIMETE

| Folder | Topic | Main methods |
|---|---|---|
| [`Assignment1_Linear_systems_and_ODEs`](Assignment1_Linear_systems_and_ODEs) | Linear systems and initial value problems | Relaxation (SOR) and spectral radius; explicit/implicit Euler, modified Euler, Heun, RK4; orders of convergence in the L1, L2 and L∞ norms; RK4 for a system of ODEs; Simpson's rule and RK4 derived by hand (PDF) |
| [`Assignment2_Finite_differences_PDEs`](Assignment2_Finite_differences_PDEs) | Boundary value problems and PDEs | Finite differences with Robin conditions (second-order boundary formulas); heat equation with an implicit scheme and analysis of the discrete decay rate; transport equation with an upwind θ-scheme, stability and numerical diffusion |
| [`Project07_Square_Roots`](Project07_Square_Roots) | Root finding (group project, Python course) | Newton's method and bisection, quadratic and linear convergence, robust input handling |

## Highlights

- **Relaxation method:** the number of iterations is predicted from the spectral radius of the iteration matrix,
  which also explains why the method diverges for ω ≥ 1.7.
- **ODE solvers:** the measured orders (1, 2 and 4) match the theory in the three norms.
  The notebook also includes a stability test with a large time step.
- **Finite differences:** second-order formulas are used for the boundary conditions, so the whole method is of order 2.
  This is checked on a problem with a known solution.
- **Heat equation:** the empirical law u(P_m, 1) ≈ e^{-9.6 k} is explained exactly.
  The scheme decays like (1 + kΔt λ_h)^{-N_t}, with λ_h = (4/h²) sin²(πh/2), and the fitted rate tends to π² as the grid is refined.
- **Transport equation:** the θ-scheme is compared with the exact solution, and its stability condition c(1 − 2θ) ≤ 1 is checked numerically.
  The notebook also explains why the condition u(1, t) = 0 is incompatible with transport to the right.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook
```

Python 3 with NumPy and Matplotlib is enough.
