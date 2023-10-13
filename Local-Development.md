Local Installation
------------------
The easiest way to set up a local development environment for SASKTRAN2 is to first create a conda environment with all of the required dependencies

`conda create -n sasktran2-dev-env -c conda-forge python=3.11 numpy pybind11 spdlog matplotlib xarray ruff libblas=*=*openblas libcblas=*=*openblas liblapack=*=*openblas liblapacke=*=*openblas eigen scikit-build-core catch2 openblas`

After creating the environment, activate it with 

```
conda activate sasktran2-dev-env
```

and run

```
pip install -e .
```
to install the package locally.

IDE Configuration
-----------------
First run

`python -c "import os; print(os.environ['CONDA_PREFIX'])"`

which will print out a directory.  Make note of this directory.

Visual Studio Code
==================
Open the folder in vscode. Do ctrl+shift+P to open the settings search menu, and select "Preferences: Open Workspace Settings (JSON). Add the following to the file:

```
    "cmake.configureArgs": [
        "-DCMAKE_PREFIX_PATH=CONDA_ENV_ROOT",
        "-DSKTRAN_BLAS_VENDOR=OpenBLAS",
        "-DCOPY_TESTING_DLLS=ON",
        "-DBUILD_TESTS=ON"
    ]
```
where `CONDA_ENV_ROOT` is the path found from above.  NOTE on windows it is necessary to append `/Library` to the path.




