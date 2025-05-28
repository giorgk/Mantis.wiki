The [CPP](https://github.com/giorgk/Mantis/tree/master/CPP) contains two distinct projects:

* **MantisServer**: Contains the source code for the main Mantis executable (server component).
* **TestClient**: Includes the code for the MantisClient executable, which communicates with the main server through scripting APIs.

## MantisServer
### Prerequisites
FMantisServer is built using [cmake](https://cmake.org)and requires the following dependencies:

* [Boost](https://www.boost.org) (with at least ASIO, Program Options, and Thread components)
* [HDF5](https://www.hdfgroup.org/solutions/hdf5/) (via [HighFive](https://bluebrain.github.io/HighFive/)).

For simplified dependency management on Linux and Windows, we recommend using [vcpkg](https://vcpkg.io)

### Build Instructions
1. **Install Dependencies**:</br>
    Ensure the following components are installed:
    * Boost (including ASIO, Program Options, and Thread)
    * HighFive library
2. **Configure the Build**:
```
cmake \
-DCMAKE_TOOLCHAIN_FILE=path\to\vcpkg\scripts\buildsystems\vcpkg.cmake \
-DUS
```
Where: `USEHF` enables/disables HDF5 functionality

3. **Compile the code**:
```
make
```

4. **Verify the Build**:</br>
Execute the following command to confirm successful compilation:

```
.\MantisServer.exe -v
```
Expected output:
```
|------------------|
|  Mantis Server   |
| Version : 2.2.08 |
|    by  giorgk    |
|------------------|
```

## MantisClient
### Overview
The MantisClient utility facilitates communication with the MantisServer by sending messages and processing responses. Valid responses are automatically written to an output file for downstream analysis by other programs.

### Dependencies

* Only the Boost library is needed for MantisClient
* Cmake to build configuration. The CMakeLists.txt file is located at CPP/TestClient/TestClient

### Build Instructions
1. Navigate to the project directory and create a buid directory:
```
cd CPP/TestClient/TestClient
mkdir build
cd build
```
2. i) Configure with [SPACK](https://spack.io)
Activate the SPACK environment (e.g MANTIS)
```
spack env activate MANTIS
```
Configuration
```
cmake ..
```
If CMake selects system Boost instead of SPACK's version:
```
cmake -DBoost_NO_BOOST_CMAKE=TRUE \
      -DBoost_NO_SYSTEM_PATHS=TRUE \
      -DBOOST_ROOT:PATHNAME=/path/to/spack/environments/MANTIS/.spack-env/view ..
```
2. ii) Configure with [vcpkg](https://vcpkg.io)
```
cmake -DCMAKE_TOOLCHAIN_FILE=/path/to/vcpkg/scripts/buildsystems/vcpkg.cmake ..
```
3. Compilation (Both Methods)
```
make
```
4. Verification
After successful compilation, the executable will be available in the build directory.

