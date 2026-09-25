# Background: General Relativity and Numerical Solution

[中文](背景介绍) | [English](EN-Background)

Einstein's general relativity is the fundamental theory of gravitation in modern physics. Its core, the Einstein field equations, form a set of highly nonlinear partial differential equations for which most realistic astrophysical scenarios have no analytic solution and must be solved numerically.

## The Einstein Field Equations

$$G_{\mu\nu} + \Lambda g_{\mu\nu} = \frac{8\pi G}{c^{4}}\, T_{\mu\nu}$$

Curvature of spacetime + cosmological constant term = distribution of matter/energy.

- General relativity (Einstein, 1915): gravity is not an action at a distance but a manifestation of curved spacetime geometry—matter tells spacetime how to curve, and spacetime tells matter how to move.
- The field equations relate spacetime geometry (the Einstein tensor $G_{\mu\nu}$) to the matter-energy distribution (the stress-energy tensor $T_{\mu\nu}$); in vacuum they reduce to $R_{\mu\nu} = 0$.
- Mathematically they are ten coupled, nonlinear, second-order partial differential equations. The nonlinearity arises because the gravitational field itself carries energy and acts as its own source—"gravity generates gravity".

## Limits of Analytic Solutions

Exact analytic solutions exist only under very few highly symmetric conditions:

- Schwarzschild (1916): spherically symmetric vacuum;
- Kerr (1963): axisymmetric rotating black holes.

These solutions are essential for understanding basic black hole properties, but they cannot describe truly dynamical astrophysical processes such as the inspiral and merger of binary black holes or asymmetric gravitational collapse.

## Why Numerical Solution Is Needed

When a system deviates from high symmetry (binary black holes, asymmetric collapse), the nonlinear coupling makes analytic methods fail. Numerical relativity addresses this by:

1. Performing a 3+1 decomposition of four-dimensional spacetime;
2. Converting the field equations into evolution equations plus constraint equations;
3. Solving them on supercomputers with finite difference or spectral methods.

Only numerical relativity can accurately compute the gravitational waves emitted in binary black hole mergers and provide theoretical templates for observations by LIGO/Virgo/KAGRA and other detectors.

---

Next: [Environment & Dependencies](EN-Environment) · Back to [Home](EN-Home)
