# Software Requirements

This page describes the software and environment required to build and run NuSimG4LAr.

NuSimG4LAr integrates ROOT-based GENIE event input with Geant4 particle transport simulation. The required software therefore includes a C++ development environment, Geant4, ROOT, and the tools needed to configure and compile the application.

## Operating System

The development workflow is based on a Linux environment.

The project has been developed and tested in a Linux Mint environment using GNU development tools.

Other Linux distributions may also be suitable, provided that compatible versions of Geant4, ROOT, CMake, and the required system libraries are available.

## Required Software

| Software | Purpose |
|---|---|
| Linux | Development and simulation execution environment |
| GNU C++ compiler | Compiling the simulation application |
| CMake | Configuring and generating the application build system |
| Geant4 | Particle transport and detector simulation |
| ROOT | Reading GENIE ROOT input files and processing simulation data |
| GENIE | Generating neutrino interaction event samples used as simulation input |
| Git | Retrieving and maintaining project source code |

!!! note "GENIE is an input-data dependency"

    GENIE is required to generate the neutrino interaction samples used by the workflow. However, the simulation application itself reads existing GENIE ROOT event files. Generating new GENIE samples is a separate task from compiling and running NuSimG4LAr.

## Development Environment

The following software versions and installation locations have been used in the development environment.

| Component | Development configuration |
|---|---|
| Operating system | Linux Mint |
| C++ compiler | GNU GCC 13.3.0 |
| CMake | 3.16 or newer |
| Geant4 | 11.2.1 |
| ROOT | Custom installation under `/mnt/disk01/geant4/root` in the earlier environment; a later setup used `/mnt/disk01/root` |
| Geant4 installation | `/mnt/disk01/geant4/geant4-install` |

These values describe previously used development configurations and are not necessarily mandatory version requirements for every installation.

## C++ Development Tools

A compatible C++ compiler and build tools are required.

Typical Linux packages include:

- GCC or another compatible C++ compiler
- GNU Make
- CMake
- Standard C++ development libraries

The application is configured using CMake and compiled using the generated build system.

## Geant4

[Geant4](https://geant4.web.cern.ch/) provides the particle transport simulation framework.

The installation must include:

- Geant4 libraries
- Geant4 headers
- Geant4 CMake configuration files
- Required runtime libraries

The NuSimG4LAr build configuration must be able to locate the Geant4 installation.

For the previously used development environment, the Geant4 CMake package was located at:

```text
/mnt/disk01/geant4/geant4-install/lib/cmake/Geant4
```

## ROOT

[ROOT](https://root.cern/) is required for processing the GENIE ROOT input files and for scientific analysis.

The application uses ROOT components such as:

- Core
- RIO
- Tree

The ROOT installation must provide the necessary headers, libraries, and CMake configuration.

For one of the previously used development environments, ROOT was installed under:

```text
/mnt/disk01/root
```

The ROOT libraries were located at:

```text
/mnt/disk01/root/lib
```

These paths are installation-specific and should be adjusted for other systems.

## GENIE Input Samples

The simulation requires GENIE-generated ROOT files containing event records in the gRooTracker format.

The input samples should contain the event and particle information expected by the NuSimG4LAr primary generator.

The input format and directory organization are described in [GENIE Input Data](../simulation/input-data.md).

## Runtime Library Environment

When Geant4 or ROOT is installed outside the system's standard library directories, the runtime environment may need to be configured so that the required shared libraries can be found.

For the previously used installation paths, the following environment variable was used:

```bash
export LD_LIBRARY_PATH=/mnt/disk01/geant4/geant4-install/lib:/mnt/disk01/root/lib:$LD_LIBRARY_PATH
```

This configuration is specific to the development environment. Users should substitute their own installation paths when necessary.

!!! warning "Runtime library paths"

    A successful compilation does not guarantee that the executable can run. If a required shared library cannot be found, the runtime library environment may need to be configured.

## Verify the Environment

The following commands can be used to check the availability of the basic development tools:

```bash
g++ --version
cmake --version
root-config --version
```

The Geant4 installation can also be checked by locating its CMake package directory and confirming that its libraries are available.

These checks do not replace a successful application build and execution test.

## Next Steps

After installing and verifying the required software, proceed to:

- [Environment Setup](environment.md)
- [Building the Application](building.md)
- [Running the First Simulation](first-run.md)
