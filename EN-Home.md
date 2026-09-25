# AMSS-NCKU Numerical Relativity Code

[中文](Home) | [English](EN-Home)

**A numerical relativity code developed jointly by research teams from multiple Chinese institutions, dedicated to frontier research in black hole physics and gravitational-wave astrophysics.**

- Website: <https://nr-amss-ncku.cn>
- Code: <https://github.com/xiaoqu0000/NR-amssncku>
- Release: <https://doi.org/10.5281/zenodo.18674727>
- License: LGPL-2.1

## What is AMSS-NCKU?

AMSS-NCKU is a numerical relativity code developed in China. It numerically solves Einstein's equations using the finite difference method together with adaptive mesh refinement (AMR), and computes the evolution of the gravitational field over time.

AMSS-NCKU can successfully handle single, binary, triple, and multiple black hole systems, computing their time evolution and the gravitational waves radiated during these processes. The code supports four evolution systems and implements hybrid CPU + GPU computing:

| Evolution system | Description |
| --- | --- |
| BSSN | Conformal traceless decomposition; vacuum evolution of GR rotating black holes |
| Z4c | Constraint-damping formulation with better accuracy and stability |
| BSSN-EM | Coupled to the Maxwell electromagnetic field (charged black holes) |
| BSSN-EScalar | Coupled to the scalar field of scalar-tensor F(R) theory |

## Core Features

| Feature | Description | Details |
| --- | --- | --- |
| Gravitational field evolution | BSSN / Z4c / BSSN-EM / BSSN-EScalar; 2nd/4th/6th/8th-order finite differences; hybrid CPU + GPU | [Gravitational Field Evolution](EN-Evolution) |
| Adaptive mesh refinement | Independent Box-in-Box AMR (Patch / Shell-Patch), 10+ levels | [Adaptive Mesh Refinement](EN-AMR) |
| Gravitational wave extraction | Weyl scalar ψ₄, spin-weighted spherical harmonic decomposition, radius extrapolation | [Gravitational Wave Extraction](EN-GW-Extraction) |
| Input script and automated workflow | One input script plus one command: initial data, compilation, evolution, and plotting | [Input File](EN-Input-File) · [Simulation Workflow](EN-Workflow) |

## Quick Start

1. Install dependencies: [Environment & Dependencies](EN-Environment)
2. Edit the input script: [Input File](EN-Input-File)
3. Start the simulation: [Simulation Workflow](EN-Workflow)

```bash
python3 AMSS_NCKU_Program.py
```

## Project at a Glance

- First released in 2008; more than 15 years of continuous development
- 8 collaborating institutions, 10+ related publications, 1000+ simulation runs
- Supports single, binary, triple, and multiple black hole systems
- Supports both Patch and Shell-Patch AMR structures with 10+ grid levels
- Hybrid CPU + GPU computing; since 2026 the C/C++ core uses hybrid MPI + OpenMP parallelization (up to 4x speedup)

## Wiki Contents

| Page | Content |
| --- | --- |
| [Background](EN-Background) | General relativity, Einstein's equations, and why numerics are needed |
| [Development History](EN-History) | Version evolution and update records since 2008 |
| [Gravitational Field Evolution](EN-Evolution) | BSSN / Z4c / extended formulations and numerical methods |
| [Adaptive Mesh Refinement](EN-AMR) | Patch and Shell-Patch multi-level grids |
| [Gravitational Wave Extraction](EN-GW-Extraction) | ψ₄, multipole decomposition, and extrapolation |
| [Environment & Dependencies](EN-Environment) | Compilers, MPI, Python packages, tips, and declaration |
| [Input File](EN-Input-File) | Complete AMSS_NCKU_Input.py and parameter reference |
| [Simulation Workflow](EN-Workflow) | From the input script to visualization |
| [Applications](EN-Applications) | Binary black holes, many-body problem, GW astronomy, AI |
| [Future Plans](EN-Future) | Highly symmetric systems and neutron star simulations |
| [Team](EN-Team) | Developers and collaborating institutions |
| [References](EN-References) | Representative publications |

## Citation

If AMSS-NCKU is useful for your research, please cite:

> Qiao, C.-K., Zheng, Y. & Cao, Z.-J. *AMSS–NCKU: A user-friendly numerical relativity code with a Python interface.* Astronomy and Computing **55**, 101093 (2026). [arXiv:2509.21652](https://arxiv.org/abs/2509.21652)

Founding paper:

> Cao, Z.-J., Yo, H.-J. & Yu, J.-P. *Reinvestigation of moving punctured black holes with a new code.* Physical Review D **78**, 124011 (2008). [arXiv:0812.0641](https://arxiv.org/abs/0812.0641)

See [References](EN-References) for the full list.
