# Lorenz System Analysis — Numerical Methods for ODEs

A numerical study of the Lorenz system using classical ODE solvers, implemented in Python as part of the coursework for *Numerical Methods for Ordinary Differential Equations* at Technische Universität Chemnitz.

---

## Overview

The Lorenz system is a set of three coupled nonlinear differential equations originally introduced by Edward Lorenz in 1963 to model atmospheric convection. Despite its simple form, it exhibits **deterministic chaos** — solutions are highly sensitive to initial conditions, popularly known as the *Butterfly Effect*.

This project explores the Lorenz system from two angles:
- **Analytically** — proving existence, uniqueness, and stability of solutions
- **Numerically** — implementing and comparing a range of ODE solvers in Python

---

## Mathematical Background

The Lorenz system is defined by:

```
dx/dt = σ(y − x)
dy/dt = x(ρ − z) − y
dz/dt = xy − βz
```

with classical parameters **σ = 10**, **ρ = 28**, **β = 8/3**.

The analytical work in this project covers:

- **Existence & Uniqueness** — the right-hand side is a smooth polynomial vector field, so the Picard–Lindelöf theorem guarantees a unique global solution for any initial condition
- **Equilibrium Stability** — the system has three equilibria (one trivial, two symmetric). Linearisation via the Jacobian matrix shows all three are unstable for the classical parameters, which drives the chaotic behaviour
- **Sensitivity to Initial Conditions** — two trajectories starting arbitrarily close will diverge exponentially over time, quantified by a positive maximal Lyapunov exponent (λ₁ ≈ 0.906)

---

## Numerical Methods

Seven time-integration schemes were implemented and compared:

| Method | Type | Order | Notes |
|---|---|---|---|
| Explicit Euler | Explicit, one-step | O(h) | Simple but unstable for large step sizes |
| Implicit Euler | Implicit, one-step | O(h) | Stable but over-damps chaotic structure |
| Heun's Method | Explicit, one-step | O(h²) | Better accuracy, predictor-corrector |
| Adams–Bashforth 2 (AB2) | Explicit, multi-step | O(h²) | Second-order at half the cost of Heun |
| Adams–Moulton 2 (AM2) | Implicit, one-step | O(h²) | A-stable but dissipative at large steps |
| Runge–Kutta 4 (RK4) | Explicit, one-step | O(h⁴) | High accuracy, excellent attractor fidelity |
| Adaptive RKF45 | Explicit, embedded | O(h⁴⁻⁵) | Automatic step-size control, used as reference solution |

Each method was tested across multiple step sizes (h = 0.001, 0.01, 0.02) and evaluated on:
- Visual reproduction of the Lorenz attractor in 3D phase space
- Global error convergence on a log-log scale against the RKF45 reference
- Statistical validation via time-averaged quantities ⟨z⟩ over long simulations

---

## Key Results

**Low-order methods are highly step-size sensitive.**
Explicit Euler produces a distorted attractor for h ≥ 0.01, while Implicit Euler remains stable but artificially contracts the attractor by damping out the chaotic dynamics.

**Second-order methods strike a good balance.**
Heun and AB2 both reproduce the butterfly-shaped attractor well. AB2 achieves the same O(h²) accuracy as Heun but requires only one function evaluation per step instead of two — making it more efficient for long simulations.

**Higher-order methods are essential for chaotic systems.**
RK4 maintains excellent attractor fidelity even at moderate step sizes. The adaptive RKF45 solver automatically adjusts step size based on local error estimates, delivering high accuracy without manual tuning — making it the best choice as a reference solver.

**Stability ≠ accuracy for chaotic dynamics.**
A method can be numerically stable yet still fail to reproduce the qualitative behaviour of a chaotic system. This is a key takeaway: method selection matters beyond just stability guarantees.

### Attractor Visualisations

> *Visualisations to be added — phase-space plots of the Lorenz attractor for each method and step size.*

---

## References

- E. Hairer, S. P. Nørsett, G. Wanner — *Solving Ordinary Differential Equations I* (Springer, 1993)
- E. N. Lorenz — *Deterministic Nonperiodic Flow*, Journal of the Atmospheric Sciences, 1963
- S. H. Strogatz — *Nonlinear Dynamics and Chaos* (CRC Press, 2015)
- C. Sparrow — *The Lorenz Equations: Bifurcations, Chaos, and Strange Attractors* (Springer, 1982)

---

*Coursework project supervised by Prof. Dr. Fleurianne Bertrand and Tugay Dağlı, TU Chemnitz, Feb 2025.*
