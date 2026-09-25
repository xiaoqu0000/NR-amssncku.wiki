# Development History

[中文](开发历史) | [English](EN-History)

The development of the AMSS-NCKU numerical relativity code spans more than a decade of international collaboration and continuous iteration.

## 2008: Birth of the Code

In 2008 the AMSS-NCKU code was developed, implementing numerical solutions of the BSSN equations. It could simulate the time evolution of binary and multiple black hole systems and compute the gravitational waves released in these processes.

## 2011–2013: Z4c Equations and F(R) Gravity

AMSS-NCKU implemented the Z4c constraint-damping formulation, greatly improving computational accuracy and numerical stability. Support for coupling BSSN with an F(R) gravitational scalar field was added as well.

## 2013–2016: Hybrid CPU + GPU Computing

For the BSSN equations, AMSS-NCKU implemented hybrid CPU and GPU computing, significantly improving efficiency and providing hardware acceleration for large-scale simulations.

## 2024–2025: Python Interface

The team at Chongqing University of Technology further developed AMSS-NCKU in Python, completing a user-friendly interface that automates the original workflow as much as possible.

## 2026: C/C++ Core Upgrade and Improved Orbital Initial Data

- The C/C++ core of AMSS-NCKU was upgraded to a CPU-optimized version developed by students from Zhejiang University. It employs hybrid MPI + OpenMP parallel computing, yielding up to a 4x speedup over the original pure MPI code, and provides Jupyter Notebook support.
- The `Automatically-BBH` branch was updated and debugged, improving the accuracy of post-Newtonian calculations for quasi-circular binary orbits—users no longer need to input initial momenta manually to obtain a reasonably accurate binary black hole simulation.

## Update Records

| Date | Update |
| --- | --- |
| September 2025 | First commit |
| December 2025 | Automatic plotting of gravitational wave amplitudes |
| January 2026 | Fixed some bugs |
| February 2026 | Added English and Chinese language support |
| April 2026 | Added Jupyter Notebook support |
| September 2026 | CPU-optimized C code from Zhejiang University (hybrid MPI + OpenMP, up to 4x speedup); Jupyter Notebook support |
| September 2026 | Updated and debugged the Automatically-BBH branch, improving the accuracy of post-Newtonian calculations for quasi-circular binary black hole orbits |

---

Next: [Applications](EN-Applications) · Back to [Home](EN-Home)
