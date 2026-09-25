# Environment & Dependencies

[中文](环境依赖) | [English](EN-Environment)

Compilers, MPI, Python, and libraries required by AMSS-NCKU. The following uses Ubuntu 22.04 as an example (adjust the package manager commands for other Linux distributions).

## 1. Install the C++ / Fortran / CUDA compilers

```bash
sudo apt-get install gcc
sudo apt-get install gfortran
sudo apt-get install make
sudo apt-get install build-essential
sudo apt-get install nvidia-cuda-toolkit    # optional: GPU computing
```

## 2. Install the MPI tool

```bash
sudo apt install openmpi-bin
sudo apt install libopenmpi-dev
```

## 3. Install Python3

```bash
sudo apt-get install python3
sudo apt-get install python3-pip
```

## 4. Install the required Python packages

```bash
pip install numpy
pip install scipy
pip install matplotlib
pip install SymPy
pip install opencv-python
```

## 5. Install the OpenCV tool

```bash
sudo apt-get install libopencv-dev
sudo apt-get install python3-opencv
```

## Compilation Settings

Modify the `makefile.inc` file in the `AMSS_NCKU_source` directory and change the settings according to your computer.

- The settings for Ubuntu 22.04 are already complete and do not need to be modified.
- Since September 2026 the underlying C/C++ code has undergone major revisions, so the configuration in `makefile.inc` differs from that of earlier versions (pay special attention when compiling).

## Related Pages

- [Input File](EN-Input-File): the complete `AMSS_NCKU_Input.py` and a parameter reference
- [Simulation Workflow](EN-Workflow): usage steps after installation
- [Development History](EN-History): version update records

---

[中文](环境依赖) | [English](EN-Environment) · Next: [Simulation Workflow](EN-Workflow) · Back to [Home](EN-Home)
