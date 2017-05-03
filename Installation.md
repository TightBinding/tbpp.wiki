# Getting Binaries

TODO

# Building From Source

TightBinding++ uses a modular cmake build system with five build targets:

| Build Target       | CMake Variable     | Description                                                   |
| ---                | ---                | ---                                                           |
| libtbpp            | *built by default* | Static C++ library containing all TBPP algorithms and modules |
| tbrun              | *built by default* | Stand-alone executable for solving (\*.tbpp) files            |
| tbeditor           | `TBPP_WITH_EDITOR` | The TBPP editor GUI                                           |
| python tbpp module | `TBPP_WITH_PYTHON` | A Python module for accessing TBPP algorithms from Python 3   |
| documentation      | `TBPP_WITH_DOC`    | C++ API and user documentation                                |


## Dependencies

Dependencies for building *libtbpp* and *tbrun* targets:

- cmake (>= 3.2, required)
- c/c++ compiler with C++11 support and optionally OpenMP support (required)
- HDF5 (>= 1.8, optional built-in version provided)

Dependencies for building *python tbpp module*:

- Python 3
- NumPy

Dependencies for building *tbeditor*:

- Qt5 SDK (>= 5.2, required)
- VTK (>= 7.1, optional, built-in version provided)

Dependencies for building *documentation* target:

- Doxygen (>= 1.8, required)


## Common Build Variables
Below is a description of common CMake build parameters used to configure the
project.

| CMake Variable           | Type | Description                                                                                     |
| ---                      | ---  | ---                                                                                             |
| `CMAKE_INSTALL_PREFIX`   | PATH | Where to install TBPP (ex. /home/MYUSER/tbpp)                                                   |
| `TBPP_WITH_EDITOR`       | BOOL | Whether to build the TBPP Editor (default: OFF)                                                 |
| `TBPP_WITH_PYTHON`       | BOOL | Whether to build the Python 3 module (default: OFF)                                             |
| `TBPP_WITH_DOC`          | BOOL | Whether to build the Doxygen API documentation (default: OFF)                                   |
| `TBPP_WITH_OPENMP`       | BOOL | Enable OpenMP multithreading (requires compiler support) (default: OFF)                         |
| `TBPP_WITH_HDF5`         | BOOL | Enable HDF5 file support (default: ON)                                                          |
| `TBPP_WITH_SYSTEM_EIGEN` | BOOL | Build using the system Eigen instead of using built-in version (default: ON)                    |
| `TBPP_WITH_SYSTEM_HDF5`  | BOOL | Build using the system HDF5 instead of using built-in version (default: ON)                     |
| `TBPP_WITH_SYSTEM_VTK`   | BOOL | Build using the system VTK instead of using built-in version (default: ON)                      |
| `EIGEN3_INCLUDE_DIR`     | PATH | Directory containing `Eigen` directory with headers (ex. /usr/include/eigen3)                   |
| `Qt5_DIR`                | PATH | Directory containing `Qt5Config.cmake` used to specify Qt5 environment (ex. /usr/lib/cmake/Qt5) |
| `HDF5_DIR`               | PATH | Directory containing `hdf5-config.cmake` (if using system HDF5) (ex. /usr/share/cmake/hdf5)     |
| `VTK_DIR`                | PATH | Directory containing `VTKConfig.cmake` (if using system VTK) (ex. /usr/lib/cmake/vtk-7.1)       |
| `PYTHON_INCLUDE_DIR`     | PATH | Directory containing `Python.h` (used to specify python version)                                |
| `PYTHON_LIBRARY`         | PATH | Path to python library                                                                          |


## Building on Fedora 25

TODO

## Building on Ubuntu 16.04 LTS

TODO

## Building on macOS

### Installing Dependencies

To build a minimal version of TightBinding++ (`libtbpp.a` and `tbrun`) on macOS you
need to download the latest version of XCode from the App Store and the latest
version of [CMake](https://cmake.org/download/). If you would like to also
build the Python 3 module, you will need to install a version of Python 3 with
NumPy and associated headers. For macOS we recommend using the latest Python 3
version of [Anaconda](https://www.continuum.io/downloads). Finally building
the tbeditor requires installing a version of Qt5. Since Anaconda python ships
with the required Qt5 libraries you can simply use the Anaconda version of Qt
5 alternatively you can install the latest [Qt5
SDK](https://www.qt.io/download/).

### Building TightBinding++

- Download and unzip the latest version of the TightBinding++ source code.

- Open the CMake application and click the "Browse Source..." button and
  select the directory with the extracted TightBinding++ source code.

- In the "Where to build the binaries:" enter a temporary location where cmake
  should build TBPP (ex. `/Users/MYUSER/Desktop/tbpp_build`).

- Click "Add Entry" and add the following variables:

| CMake Variable           | Type | Description                                    |
| ---                      | ---  | ---                                            |
| `CMAKE_INSTALL_PREFIX`   | PATH | Where to install TBPP (ex. /Users/MYUSER/tbpp) |
| `TBPP_WITH_SYSTEM_EIGEN` | BOOL | Set to OFF                                     |
| `TBPP_WITH_SYSTEM_HDF5`  | BOOL | Set to OFF                                     |

- If you would like to also build the python wrapper add the following variables:

| CMake Variable       | Type     | Description                                                                     |
| ---                  | ---      | ---                                                                             |
| `TBPP_WITH_PYTHON`   | BOOL     | Set to ON                                                                       |
| `PYTHON_INCLUDE_DIR` | PATH     | Directory containing `Python.h` (ex. /Users/MYUSER/anaconda/include/pythonX.Xm) |
| `PYTHON_LIBRARY`     | FILEPATH | Path to python library (ex. /Users/MYUSER/anaconda/lib/libpythonX.Xm.dylib      |

- Click the "Configure" button. A dialog will appear asking to specify the
  generator for the project. Select "Unix Makefiles" and "Use default native
  compilers" and press "Done".

- Press "Configure" again. If more red items appear inspect the value of the
  item and press "Configure" again until no red items appear.

- Once no more red items appear press "Generate".

- Open the macOS Terminal application and issue the following two commands to
  change to the temporary build directory and start compiling TBPP:

      cd /Users/MYUSER/Desktop/tbpp_build
      make

- TBPP should download, build and install the required external dependencies (Eigen3
  and HDF5) and TBPP.

- Once compiling is finished run the following command to insure that TBPP has
  been installed:

      make install

- TBPP should now be installed in the `CMAKE_INSTALL_PATH` that we previously
  specified (ex. `/Users/MYUSER/tbpp`). The following files should now be present:

      CMAKE_INSTALL_PATH/bin/tbrun
      CMAKE_INSTALL_PATH/lib/libtbpp.a
      CMAKE_INSTALL_PATH/include/tbpp/common.h
      ...

- If you compiled the python bindings the following folder should also be present:

      CMAKE_INSTALL_PATH/lib/pytbpp
      CMAKE_INSTALL_PATH/lib/pytbpp/__init__.py
      CMAKE_INSTALL_PATH/lib/pytbpp/tbpp.so
      ...

- You may now delete the temporary build directory (ex.  /Users/MYUSER/Desktop/tbpp_build)


## Building on Microsoft Windows 10

TODO

