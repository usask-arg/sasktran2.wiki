In order to develop SASKTRAN2 locally you will need

- cmake
- C++ compiler
- A BLAS/Lapack Library
- Optionally Eigen3, spdlog, and Catch2

If you know how to install all of these things on your platform of choice, great, do that and it should work. If you don't know
where to begin, read on.


Local Installation
==================
The easiest way to set up a local development environment for SASKTRAN2 is to first create a conda environment with all of the required dependencies

`conda create -n sasktran2-dev-env -c conda-forge python=3.11 numpy pybind11 spdlog matplotlib xarray black ruff libblas=*=*openblas libcblas=*=*openblas liblapack=*=*openblas liblapacke=*=*openblas eigen scikit-build-core catch2 openblas pytest`

After creating the environment, activate it with 

```
conda activate sasktran2-dev-env
```

and run

```
pip install -e .
```
to install the package locally.

Debug Builds on Windows
-----------------------
To build the code in debug mode on windows you also need a debug version of catch2.  You can run

```
conda activate sasktran2-dev-env
git clone git@github.com:catchorg/Catch2.git

cd catch2

cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug -DCMAKE_INSTALL_PREFIX=CONDA_ENV_ROOT
cmake --build build --config Debug --target Install
cmake --build build --config Release --target Install
```
where `CONDA_ENV_ROOT` is the path described below.


IDE Configuration
=================
First run

`python -c "import os; print(os.environ['CONDA_PREFIX'])"`

which will print out a directory.  Make note of this directory.

Visual Studio Code
------------------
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


Code Style
==========
For Python code we follow the black code style (https://black.readthedocs.io/en/stable/the_black_code_style/current_style.html), and for C++ code we do not directly follow a published style.  C++ code is auto-formatted through `clang-format` so typically you do not have to worry about it.

For both we recommend using the provided pre-commit hook to automatically both format and check your code.  These can be installed with

```
pip install pre-commit
```

You can run the formatters manually by typing

```
pre-commit run -a
```

You will see output that looks like

```
check for added large files..............................................Passed
check for case conflicts.................................................Passed
check for merge conflicts................................................Passed
check for broken symlinks............................(no files to check)Skipped
check yaml...............................................................Passed
debug statements (python)................................................Passed
fix end of files.........................................................Passed
mixed line ending........................................................Passed
fix requirements.txt.................................(no files to check)Skipped
trim trailing whitespace.................................................Passed
black....................................................................Passed
ruff.....................................................................Passed
Tabs remover.............................................................Passed
cmake-format.............................................................Passed
clang-format.............................................................Passed
```

If you want, you can then run 

```
pre-commit install
```

which will set up the pre commit hooks to run automatically every-time you commit to the repository.

We highly recommend using the pre commit hooks. On every pull request these checks are automatically ran, and the code will not be merged in
if any fail.  Using the pre commit hooks locally saves everyone time.


Useful Visual Studio Code Extensions
====================================

C/C++ Extension Pack
--------------------
VS Code will likely install this by default. It includes almost mandatory extensions to develop C/C++ code

C++ TestMate
------------
Adds support for the Catch2 tests used within the project, so you can run and debug individual tests.

Python and Pylance
------------------
Almost mandatory extensions for Python development, VS Code likely will ask to automatically install them when you open a Python file.

Formatting Tools
----------------
Several extensions can help with automatic formatting:

 - `autoDocstring - Python Docstring Generator`: Helps you create Python docstrings faster
 - `Black Formatter`: Automatically formats Python code with the style the project uses
 - `Clang-Format`: Automatically formats c++ code with the style the project uses


Stub Generation
---------------
pybind11 stubs are generated for the project through

```
pybind11-stubgen sasktran2 -o src/ --root-suffix=-stubs
```