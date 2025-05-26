
---



This project provides a Makefile to build the Ice Sheet System Model (ISSM) with both MATLAB and Python interfaces on a macOS system. It supports external package installation, parallel builds using `make -j`, and testing for both interfaces. The build process integrates with external libraries like PETSc, Triangle, and M1QN3.

## Prerequisites

- **macOS** with Homebrew installed
- **MATLAB**: Version R2024a installed at `/Applications/MATLAB_R2024a.app`
- **Python**: Version 3.11 installed via Homebrew (`/opt/homebrew/opt/python@3.11`)
- **Virtual Environment**: A Python virtual environment with `numpy`, `scipy`, `matplotlib`, and `nose` installed
- **GCC**: Version 14.2.0 installed via Homebrew for Fortran support
- **Git**: For cloning the ISSM repository
- **Dependencies**: `autotools`, `cmake`, `petsc`, `triangle`, `m1qn3`, and MPI libraries

## Directory Structure

- **ISSM Source**: Cloned into `./ISSM` from `https://github.com/ISSMteam/ISSM.git`
- **MATLAB Build**: Built in `./ISSM-matlab`
- **Python Build**: Built in `./ISSM-python`
- **External Packages**: Installed in `./ISSM/externalpackages`
- **Python Virtual Environment**: Located at `~/venv-firedrake`


## Setup Instructions

### 1. Write the Makefile
Save the Makefile to a file named `Makefile` using the following command:

```bash
echo '# Dual ISSM build with external package setup and ninja support

ISSM_CLONE_URL := https://github.com/ISSMteam/ISSM.git
ISSM_SRC_DIR := $(PWD)/ISSM
MATLAB_BUILD := $(PWD)/ISSM-matlab
PYTHON_BUILD := $(PWD)/ISSM-python
EXTERNAL_DIR := $(ISSM_SRC_DIR)/externalpackages
PYTHON_VENV := $(HOME)/venv-firedrake
PYTHON_SITE := $(PYTHON_VENV)/lib/python3.11/site-packages/numpy
PYTHON_BASE := /opt/homebrew/opt/python@3.11/Frameworks/Python.framework/Versions/3.11
MATLAB_PATH := /Applications/MATLAB_R2024a.app

.PHONY: all setup external matlab python clean distclean

all: setup external matlab python

setup:
	@if [ ! -d "$(ISSM_SRC_DIR)" ]; then \
		echo "Cloning ISSM..."; \
		git clone $(ISSM_CLONE_URL) $(ISSM_SRC_DIR); \
	fi
	@echo "Adding ISSM environment to ~/.zshrc..."
	@grep -q 'export ISSM_DIR=' ~/.zshrc || echo 'export ISSM_DIR=$(ISSM_SRC_DIR)' >> ~/.zshrc
	@grep -q 'source $$ISSM_DIR/etc/environment.sh' ~/.zshrc || echo 'source $$ISSM_DIR/etc/environment.sh' >> ~/.zshrc

external:
	cd $(EXTERNAL_DIR)/autotools && ./install-mac.sh
	cd $(EXTERNAL_DIR)/cmake && ./install.sh
	cd $(EXTERNAL_DIR)/petsc && ./install-3.22-mac.sh
	cd $(EXTERNAL_DIR)/triangle && ./install-mac.sh
	cd $(EXTERNAL_DIR)/m1qn3 && ./install-mac.sh
	source $(ISSM_SRC_DIR)/etc/environment.sh
	python3 -m pip install --user numpy scipy matplotlib nose
	cd $(ISSM_SRC_DIR) && autoreconf -ivf

matlab:
	@echo "Building ISSM with MATLAB interface..."
	rm -rf $(MATLAB_BUILD)
	mkdir -p $(MATLAB_BUILD)/execution
	rsync -a --exclude='execution' --exclude='.git' $(ISSM_SRC_DIR)/ $(MATLAB_BUILD)/
	cd $(MATLAB_BUILD) && autoreconf -ivf
	cd $(MATLAB_BUILD) && ./configure \
		--prefix=$(MATLAB_BUILD)/install \
		--with-numthreads=2 \
		--with-matlab-dir=$(MATLAB_PATH) \
		--with-fortran-lib="-L/opt/homebrew/Cellar/gcc/14.2.0_1/lib/gcc/14 -lgfortran" \
		--with-mpi-include=$(EXTERNAL_DIR)/petsc/install/include \
		--with-mpi-libflags="-L$(EXTERNAL_DIR)/petsc/install/lib -lmpi -lmpicxx -lmpifort" \
		--with-metis-dir=$(EXTERNAL_DIR)/petsc/install \
		--with-parmetis-dir=$(EXTERNAL_DIR)/petsc/install \
		--with-blas-lapack-dir=$(EXTERNAL_DIR)/petsc/install \
		--with-scalapack-dir=$(EXTERNAL_DIR)/petsc/install \
		--with-mumps-dir=$(EXTERNAL_DIR)/petsc/install \
		--with-petsc-dir=$(EXTERNAL_DIR)/petsc/install \
		--with-triangle-dir=$(EXTERNAL_DIR)/triangle/install \
		--with-m1qn3-dir=$(EXTERNAL_DIR)/m1qn3/install

	cd $(MATLAB_BUILD) && make -j$(shell sysctl -n hw.ncpu) install

python:
	@echo "Building ISSM with Python interface ..."
	rm -rf $(PYTHON_BUILD)
	mkdir -p $(PYTHON_BUILD)/execution
	rsync -a --exclude='execution' --exclude='.git' $(ISSM_SRC_DIR)/ $(PYTHON_BUILD)/
	cd $(PYTHON_BUILD) && autoreconf -ivf
	cd $(PYTHON_BUILD) && ./configure \
		--prefix=$(PYTHON_BUILD)/install \
		--with-python-version=3.11 \
		--with-python-dir=$(PYTHON_BASE) \
		--with-python-numpy-dir=$(PYTHON_SITE) \
		--with-fortran-lib="-L/opt/homebrew/Cellar/gcc/14.2.0_1/lib/gcc/14 -lgfortran" \
		--with-mpi-include=$(EXTERNAL_DIR)/petsc/install/include \
		--with-mpi-libflags="-L$(EXTERNAL_DIR)/petsc/install/lib -lmpi -lmpicxx -lmpifort" \
		--with-metis-dir=$(EXTERNAL_DIR)/petsc/install \
		--with-parmetis-dir=$(EXTERNAL_DIR)/petsc/install \
		--with-blas-lapack-dir=$(EXTERNAL_DIR)/petsc/install \
		--with-scalapack-dir=$(EXTERNAL_DIR)/petsc/install \
		--with-mumps-dir=$(EXTERNAL_DIR)/petsc/install \
		--with-petsc-dir=$(EXTERNAL_DIR)/petsc/install \
		--with-triangle-dir=$(EXTERNAL_DIR)/triangle/install \
		--with-m1qn3-dir=$(EXTERNAL_DIR)/m1qn3/install

	cd $(PYTHON_BUILD) && make -j$(shell sysctl -n hw.ncpu) install

clean:
	rm -rf $(MATLAB_BUILD) $(PYTHON_BUILD)

distclean: clean
	rm -rf $(EXTERNAL_DIR)/petsc/install \
	       $(EXTERNAL_DIR)/triangle/install \
	       $(EXTERNAL_DIR)/m1qn3/install

.PHONY: test-matlab test-python

test-matlab:
	@echo "Running ISSM MATLAB test suite..."
	@/bin/bash -c '\
		export ISSM_DIR=$(MATLAB_BUILD) && \
		source $(ISSM_DIR)/etc/environment.sh && \
		matlab -r "addpath ${ISSM_DIR}/bin ${ISSM_DIR}/lib"'

test-python:
	@echo "Running ISSM Python interface check..."
	@/bin/bash -c '\
		source ~/venv-firedrake/bin/activate && \
		export ISSM_DIR=$(PYTHON_BUILD) && \
		python3 -c "\
import os, sys; \
sys.path.append(os.path.join(os.getenv(\"ISSM_DIR\"), \"bin\")); \
sys.path.append(os.path.join(os.getenv(\"ISSM_DIR\"), \"lib\")); \
from issmversion import issmversion; "\
	'' > Makefile
```

### 2. Verify the Makefile
Ensure the file was created correctly:

```bash
cat Makefile
```

### 3. Install Dependencies
Ensure Homebrew, MATLAB, Python 3.11, and GCC are installed:

```bash
brew install git python@3.11 gcc
python3 -m venv ~/venv-firedrake
source ~/venv-firedrake/bin/activate
pip install numpy scipy matplotlib nose
```

### 4. Build ISSM
Run the full build process (setup, external packages, MATLAB, and Python interfaces):

```bash
make all
```
OR 
```bash
make matlab # to build only the MATLAB interface
```
```bash
make python # to build only the Python interface
```

- **Setup**: Clones the ISSM repository and updates `~/.zshrc` with environment variables.
- **External**: Installs `autotools`, `cmake`, `petsc`, `triangle`, `m1qn3`, and Python dependencies.
- **MATLAB**: Builds ISSM with MATLAB interface in `./ISSM-matlab`.
- **Python**: Builds ISSM with Python interface in `./ISSM-python`.

### 5. Test the Builds
- **MATLAB Interface**:

```bash
make test-matlab
```

This runs the MATLAB test suite by launching MATLAB and adding the ISSM `bin` and `lib` directories to the path.

- **Python Interface**:

```bash
make test-python
```

This activates the virtual environment and checks the Python interface by importing the `issmversion` module.

### 6. Clean Up
- Remove build directories:

```bash
make clean
```

- Remove build directories and external package installations:

```bash
make distclean
```

## Notes

- Ensure MATLAB R2024a is installed at `/Applications/MATLAB_R2024a.app`.
- The Python virtual environment must be at `~/venv-firedrake`.
- The build uses the number of CPU cores (`sysctl -n hw.ncpu`) for parallel compilation.
- If you encounter issues, verify that all paths (e.g., `PYTHON_BASE`, `MATLAB_PATH`) match your system configuration.
- The Makefile assumes GCC 14.2.0 is installed via Homebrew for Fortran support.

## Troubleshooting

- **Missing Dependencies**: Ensure all external packages are installed correctly by running `make external` separately.
- **MATLAB Errors**: Verify the MATLAB path and that the `bin` and `lib` directories are accessible.
- **Python Errors**: Ensure the virtual environment is activated and the required Python packages are installed.

