# Adaptive Mesh Refinement (AMR)

[中文](自适应网格细化) | [English](EN-AMR)

AMSS-NCKU independently implements multi-level Box-in-Box mesh refinement: the grid is automatically refined near black hole horizons while keeping large-scale coverage in the wave zone, balancing accuracy and efficiency.

The spacetime scales of a binary black hole span several orders of magnitude: field gradients near the horizons are extremely large, while the gravitational-wave wavelength is much larger than the black hole scale. A uniform grid is either under-resolved or computationally prohibitive. AMSS-NCKU implements a complete Berger–Colella-style adaptive mesh refinement scheme (without relying on external AMR platforms), using different resolutions in different regions as needed.

## Two Grid Structures

The code supports two refinement grid structures:

- **Patch**: three-dimensional rectangular boxes, suited for local strong-field regions surrounding black hole horizons; they can move together with the black holes.
- **Shell-Patch**: spherical-shell grids that enclose the inner region, suited for wave propagation zones centered on the source; more efficient in strongly spherically symmetric regions.

Static outer grids (L1, L2) plus nested moving grid boxes (L3, L4): the grid spacing is halved level by level (2:1), and moving grids follow the black holes.

## Level Hierarchy and Time Synchronization

Grids are organized in levels with a fixed 2:1 resolution ratio between adjacent levels, configurable to more than 10 levels:

$$h_{\ell} = \frac{1}{2}\,h_{\ell-1}, \qquad h_{\ell} = \frac{h_{0}}{2^{\ell}}, \qquad \ell = 1, 2, \dots, L$$

$$\Delta t_{\ell} = \frac{1}{2}\,\Delta t_{\ell-1}, \qquad \ell = 1, 2, \dots, L$$

Boundary data between coarse and fine grids are exchanged via prolongation and restriction; the time step of a fine level is half that of its parent, recursively synchronized following the Berger–Oliger scheme to guarantee conservation and global consistency.

## Automatic Regridding

As black holes move and merge, refinement regions must adapt dynamically. The code periodically evaluates regions using error estimators (such as field gradients and constraint violation levels) and automatically creates, merges, or removes refinement grids, keeping computational resources focused where they are most needed.

## Features

| Feature | Description |
| --- | --- |
| Patch | Rectangular refinement boxes that can move with the black holes |
| Shell-Patch | Spherical-shell refinement |
| 10+ Levels | Configurable multi-level refinement hierarchy |
| Auto Regridding | Dynamic mesh adaptation based on error estimators |

---

Next: [Gravitational Wave Extraction](EN-GW-Extraction) · Back to [Home](EN-Home)
