# Gravitational Wave Extraction

[中文](引力波提取) | [English](EN-GW-Extraction)

Waveform extraction via the Weyl scalar ψ₄ in the Newman–Penrose formalism: multipole decomposition, radius extrapolation, and fixed-frequency integration, producing strain waveforms directly comparable with observations.

Numerical evolution directly yields the spacetime metric itself; to read off gravitational waves from a simulation, one extracts gauge-invariant curvature quantities in the wave zone. AMSS-NCKU adopts the community standard: the Weyl scalar ψ₄ method.

## Weyl Scalar ψ₄

ψ₄ is extracted on spheres of finite radius far from the strong-field region. In the asymptotically flat region, the second time derivative of ψ₄ corresponds to the tidal force and is directly related to the two polarizations of the strain:

$$\psi_{4} = \ddot{h}_{+} - i\,\ddot{h}_{\times}$$

where $h_{+}$ and $h_{\times}$ are the two polarization components.

## Spin-Weighted Spherical Harmonic Decomposition

ψ₄ on the sphere is expanded in spin-weighted spherical harmonics, giving multipole components $\psi_{4}^{\ell m}(r)$:

$$\psi_{4}^{\ell m}(r) = \int \psi_{4}(r,\theta,\varphi)\; {}_{-2}Y_{\ell m}^{*}(\theta,\varphi)\; d\Omega$$

where ${}_{-2}Y_{\ell m}$ are spin-weighted spherical harmonics of weight $-2$. The dominant radiation of binary black holes is usually the $\ell = m = 2$ mode; higher modes are also important for testing general relativity and precisely measuring system parameters.

## Radius Extrapolation and Waveform Computation

The code extracts wave signals at multiple finite radii and removes finite-radius effects by extrapolation; the strain $h_{+}$ and $h_{\times}$ are computed with inverse Fourier transforms and fixed-frequency integration.

## Direct Comparison with Observation

The final output is the standard multipolar strain waveform $h_{+} - i h_{\times}$, which can be matched-filtered against LIGO/Virgo/KAGRA data for signal identification, parameter estimation, and consistency tests of general relativity.

---

Next: [Development History](EN-History) · Back to [Home](EN-Home) · See the automatic plotting results in [Simulation Workflow](EN-Workflow)
