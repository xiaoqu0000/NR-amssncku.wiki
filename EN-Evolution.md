# Gravitational Field Evolution

[中文](引力场演化) | [English](EN-Evolution)

AMSS-NCKU uses the BSSN and Z4c formulations, their extensions, and high-order finite differences to stably solve Einstein's field equations and compute the dynamical evolution of the gravitational field.

## Einstein's Field Equations

$$G_{\mu\nu} + \Lambda g_{\mu\nu} = \frac{8\pi G}{c^{4}}\, T_{\mu\nu}$$

$G_{\mu\nu}$ is the Einstein tensor, $\Lambda$ the cosmological constant, and $T_{\mu\nu}$ the stress-energy tensor; black hole evolution usually only requires the vacuum case.

## 3+1 Decomposition and ADM Metric

$$ds^{2} = -\alpha^{2}dt^{2} + \gamma_{ij}\left(dx^{i} + \beta^{i}dt\right)\left(dx^{j} + \beta^{j}dt\right)$$

The three-metric $\gamma_{ij}$, the lapse function $\alpha$, and the shift vector $\beta^i$ together describe the spacetime geometry.

## Constraint Equations

Under the 3+1 decomposition, Einstein's equations split into constraint equations and evolution equations. The constraints must be satisfied on every spatial slice (vacuum):

$$R^{(3)} + K^{2} - K_{ij}K^{ij} = 0$$

$$D_{j}\left(K^{ij} - \gamma^{ij}K\right) = 0$$

## ADM Evolution Equations

$$ \partial_{t}\gamma_{ij} = -2\alpha K_{ij} + \mathcal{L}_{\beta}\gamma_{ij} $$

$$ \partial_{t}K_{ij} = -D_{i}D_{j}\alpha + \alpha\left(R_{ij} - 2K_{ik}K^{k}_{\ j} + KK_{ij}\right) + \mathcal{L}_{\beta}K_{ij} $$

The ADM equations, however, are numerically unstable: constraints are not exactly preserved, constraint violations accumulate and grow rapidly, and the system does not satisfy known hyperbolicity conditions. Simulations of strong-field processes with ADM collapse within a short time, so modern numerical relativity uses the more stable BSSN and Z4c formulations instead.

## BSSN Conformal Traceless Decomposition

$$\phi \equiv \frac{1}{12}\ln\gamma, \quad \tilde{\gamma}_{ij} \equiv e^{-4\phi}\gamma_{ij}, \quad \det(\tilde{\gamma}_{ij}) = 1$$

$$K \equiv \gamma^{ij}K_{ij}, \quad \tilde{A}_{ij} \equiv e^{-4\phi}\left(K_{ij} - \frac{1}{3}\gamma_{ij}K\right), \quad \tilde{\gamma}^{ij}\tilde{A}_{ij} = 0$$

$$\tilde{\Gamma}^{i} \equiv -\partial_{j}\tilde{\gamma}^{ij}$$

## BSSN Evolution Equations (Vacuum)

$$\partial_{t}\phi = \beta^{i}\partial_{i}\phi - \frac{1}{6}\alpha K + \frac{1}{6}\partial_{i}\beta^{i}$$

```math
\partial_{t}\tilde{\gamma}_{ij} = \beta^{k}\partial_{k}\tilde{\gamma}_{ij} - 2\alpha\tilde{A}_{ij}
+ \tilde{\gamma}_{ki}\partial_{j}\beta^{k} + \tilde{\gamma}_{kj}\partial_{i}\beta^{k}
- \frac{2}{3}\tilde{\gamma}_{ij}\partial_{k}\beta^{k}
```

```math
\partial_{t}K = \beta^{i}\partial_{i}K - D^{i}D_{i}\alpha
+ \alpha\left(\tilde{A}_{ij}\tilde{A}^{ij} + \frac{1}{3}K^{2}\right)
```

```math
\partial_{t}\tilde{A}_{ij} = \beta^{k}\partial_{k}\tilde{A}_{ij}
+ e^{-4\phi}\left[\alpha R_{ij} - D_{i}D_{j}\alpha\right]^{\mathrm{TF}}
+ \alpha\left(K\tilde{A}_{ij} - 2\tilde{A}_{ik}\tilde{A}^{k}_{\ j}\right)
+ \tilde{A}_{ki}\partial_{j}\beta^{k} + \tilde{A}_{kj}\partial_{i}\beta^{k}
- \frac{2}{3}\tilde{A}_{ij}\partial_{k}\beta^{k}
```

```math
\partial_{t}\tilde{\Gamma}^{i} = \beta^{j}\partial_{j}\tilde{\Gamma}^{i}
- 2\tilde{A}^{ij}\partial_{j}\alpha
+ 2\alpha\left(\tilde{\Gamma}^{i}_{jk}\tilde{A}^{kj}
- \frac{2}{3}\tilde{\gamma}^{ij}\partial_{j}K
+ 6\tilde{A}^{ij}\partial_{j}\phi\right)
- \tilde{\Gamma}^{j}\partial_{j}\beta^{i}
+ \frac{2}{3}\tilde{\Gamma}^{i}\partial_{j}\beta^{j}
+ \frac{1}{3}\tilde{\gamma}^{ij}\partial_{j}\partial_{k}\beta^{k}
+ \tilde{\gamma}^{jk}\partial_{j}\partial_{k}\beta^{i}
```

The Ricci tensor is decomposed into a conformal part and a conformal-factor part:

$$R_{ij} = \tilde{R}_{ij} + R^{\phi}_{ij}$$

```math
\tilde{R}_{ij} = -\frac{1}{2}\tilde{\gamma}^{mn}\partial_{m}\partial_{n}\tilde{\gamma}_{ij}
+ \tilde{\gamma}_{k(i}\partial_{j)}\tilde{\Gamma}^{k}
+ \tilde{\Gamma}^{k}\tilde{\Gamma}_{(ij)k}
+ \tilde{\gamma}^{mn}\left(2\tilde{\Gamma}^{k}_{m(i}\tilde{\Gamma}_{j)kn}
+ \tilde{\Gamma}^{k}_{in}\tilde{\Gamma}_{kmj}\right)
```

```math
R^{\phi}_{ij} = -2\tilde{D}_{i}\tilde{D}_{j}\phi
- 2\tilde{\gamma}_{ij}\tilde{D}^{k}\tilde{D}_{k}\phi
+ 4\tilde{D}_{i}\phi\,\tilde{D}_{j}\phi
- 4\tilde{\gamma}_{ij}\tilde{D}^{k}\phi\,\tilde{D}_{k}\phi
```

BSSN recasts constraint propagation into a hyperbolic-like form; together with the moving puncture gauge (1+log slicing and Gamma-driver shift), it enables stable binary black hole evolutions of several thousand $M$.

## Z4c Constraint Damping

Z4c extends BSSN by explicitly introducing the constraint-propagation field $\Theta$ and constraint-damping terms, so that constraint violations propagate as waves and decay exponentially—the remedy for the constraint-violation accumulation of the ADM system. The Z4c implementation in AMSS-NCKU significantly improves accuracy and numerical stability, performing excellently in strong-field problems such as binary black hole mergers.

## Extended Formulations and Numerical Methods

Besides standard BSSN and Z4c, the code supports:

- **BSSN-EM**: coupled to the Maxwell electromagnetic field (charged black holes);
- **BSSN-EScalar**: coupled to the scalar field of F(R) gravity (scalar-tensor theory).

Spatial discretization uses 2nd/4th/6th/8th-order finite differences, time integration uses Runge-Kutta methods, and Kreiss–Oliger dissipation suppresses high-frequency noise. Hybrid CPU + GPU computing is implemented for the BSSN equations.

> Note: GPU computing currently supports the BSSN formulation only.

---

Next: [Adaptive Mesh Refinement](EN-AMR) · Back to [Home](EN-Home)
