# Simulation Workflow

[中文](模拟流程) | [English](EN-Workflow)

The AMSS-NCKU workflow can be summarized as "modify one input script + run one command": the input script `AMSS_NCKU_Input.py` specifies the black hole system and numerical settings, and running `python3 AMSS_NCKU_Program.py` automatically completes the whole process from initial data generation to visualization.

## Usage Steps

0. **Set the compilation parameters**: modify `makefile.inc` in the `AMSS_NCKU_source` directory according to your computer. The settings for Ubuntu 22.04 are already complete; note that since September 2026 this file differs from earlier versions, so pay attention when compiling.
1. **Modify the input**: enter the AMSS-NCKU code folder and edit the parameters in `AMSS_NCKU_Input.py`, then save it (see [Input File](EN-Input-File)).
2. **Start AMSS-NCKU**: run `python AMSS_NCKU_Program.py` or `python3 AMSS_NCKU_Program.py` in the terminal.

```bash
# Start: initial data -> automatic compilation -> evolution -> automatic plotting
python3 AMSS_NCKU_Program.py
```

## Fully Automated Workflow

```text
[1] Write the input script AMSS_NCKU_Input.py
    physical parameters & numerical settings (masses, spins, AMR grids, ...)
                |
                v
[2] Automatic initial data generation (TwoPuncture)
    solve the Hamilton & momentum constraints for the t=0 initial field
                |
                v
[3] Automatic compilation & execution (evolution code ABE)
    recompile as needed, run the simulation, solve BSSN / Z4c equations
                |
                v
[4] Automatic visualization
    orbits, gravitational waveforms, constraint violations, horizon parameters
```

An interactive module checks grid levels, resolutions, and other parameters before the run and provides guidance, which is convenient for beginners.

## Automatic Plotting Results

After the run, the Python interface automatically generates figures from the binary and ASCII output, with no third-party plotting software required:

- Black hole trajectories (2D / 3D)
- Weyl scalar ψ₄ and gravitational-wave strains h₊, h×
- Hamilton constraint violation
- ADM mass and ADM momentum
- 2D heat maps / 3D surface plots of the conformal factor and the trace of the extrinsic curvature TrK

## Jupyter Notebook

The interface also supports cell-by-cell execution in Jupyter Notebook (added in April 2026), suitable for teaching and interactive use: load the interface modules and choose the interface language (Chinese / English), then run the parameter, computation, and plotting cells in order. A Jupyter Notebook version of the input file, `AMSS_NCKU_Input.ipynb`, is provided as well.

## Related Pages

- [Environment & Dependencies](EN-Environment): compilers, MPI, Python, and libraries
- [Input File](EN-Input-File): complete input script and parameter reference

---

[中文](模拟流程) | [English](EN-Workflow) · Next: [Input File](EN-Input-File) · Back to [Home](EN-Home)
