---
### Prerequisites

To run specific applications such as `icepack` or `issm`, you must first install the external dependencies listed in `external_requirements.txt`. These include libraries such as:

- `firedrake`
- `issm`
- `mpich`
- `gmsh`

These dependencies **require manual installation** and **cannot be installed automatically via `pip`**.

Please follow the official installation instructions for each package:
- Icepack: [https://icepack.github.io/install](https://icepack.github.io/install)  
- ISSM: [https://issm.jpl.nasa.gov/download](https://issm.jpl.nasa.gov/download)

> **Important Notes on Dependencies**
>
> - The `requirements.txt` file includes only the core dependencies required to install and run ICESEE.
> - Dependencies for external models are not included, except for `flowline_model` and `lorenz96`. If you plan to use or extend other supported models, you must install their requirements manually.
> - To run ICESEE in parallel using MPI, ensure that either OpenMPI or a compatible MPICH variant is installed on your system.
> - If you are integrating ICESEE with an existing Python application or environment, refer to **Option 4 (Manual Installation)** for a custom setup.

### ICESEE installation
ICESEE can be installed as a Python package for general use or set up for development. Choose the appropriate method below based on your needs.

### Option 1: Install as a Python Package (General Use)

To use ICESEE as a Python module, install it via pip:

```bash
pip install ICESEE
```

This installs the latest released version of ICESEE from PyPI 

### Option 2: Virtual Environment + Package Installation (Recommended for Development)

Clone the repository and set up a virtual environment with the package installed:

```bash
git clone https://github.com/KYANJO/ICESEE.git
cd ICESEE
chmod +x setup_venv.sh
./setup_venv.sh
source icesee-env/bin/activate
make install
```

- `setup_venv.sh` creates a virtual environment named `icesee-env` with the project directory in `PYTHONPATH` and installs dependencies from `requirements.txt`.
- `make install` installs ICESEE in editable mode (`pip install -e .`),  along with dependencies listed in `requirements.txt`, making `PYTHONPATH` unnecessary.

### Option 3: Virtual Environment + PYTHONPATH (Development)

Clone the repository and set up a virtual environment with `PYTHONPATH` configured:

```bash
git clone https://github.com/KYANJO/ICESEE.git
cd ICESEE
chmod +x setup_venv.sh
./setup_venv.sh
source icesee-env/bin/activate
```

The virtual environment automatically includes the project directory in `PYTHONPATH` via `sitecustomize.py` together with dependencies from `requirements.txt`.

### Option 4: Manual PYTHONPATH Setup (Development)

> This option is good when the application to be extendend to ICESEE already has its own environment, to avoid dependency conflicts consider this option. 

Clone the repository and manually configure `PYTHONPATH`:

```bash
git clone https://github.com/KYANJO/ICESEE.git
cd ICESEE
make setup
source ~/.bashrc  # or source ~/.zshrc
pip install -r requirements.txt
```

Alternatively, for Windows:

```cmd
git clone https://github.com/KYANJO/ICESEE.git
cd ICESEE
setup_env.bat
```

- `make setup` or `setup_env.bat` adds the project directory to `PYTHONPATH`.
- Run `source ~/.bashrc` (or equivalent) to apply changes.

### Windows Setup (Development)

For Windows users, after cloning:

1. Set up a virtual environment:
```cmd
setup_venv.bat
icesee-env\Scripts\activate
```

2. Install ICESEE:
```cmd
make install
```

Or use `PYTHONPATH`:
```cmd
setup_env.bat
```

---
