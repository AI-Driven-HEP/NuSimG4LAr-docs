# Environment Setup

This page describes how to configure the Linux development environment for NuSimG4LAr.

The simulation application depends on Geant4 and ROOT. When these packages are installed in custom locations, their environment settings must be configured so that the build system can locate their files and the operating system can load their shared libraries.

## Installation Layout

The following paths represent a previously used NuSimG4LAr development environment.

| Component | Installation Path |
|---|---|
| Geant4 | `/mnt/disk01/geant4/geant4-install` |
| Geant4 CMake package | `/mnt/disk01/geant4/geant4-install/lib/cmake/Geant4` |
| ROOT | `/mnt/disk01/root` |
| ROOT libraries | `/mnt/disk01/root/lib` |
| NuSimG4LAr project | `/mnt/disk01/geant4/projects/numu_WithoutTrack` |

These paths are examples from the development system. Users must adapt them to their own installations.

## Configure Geant4

Geant4 provides an environment setup script named `geant4.sh` in the `bin` directory of its installation.

For the example installation, initialize the Geant4 environment with:

```bash
source /mnt/disk01/geant4/geant4-install/bin/geant4.sh
```

This script can configure environment variables needed by Geant4, including paths for its tools, libraries, and datasets.

For other installations, replace the path with the actual location of the Geant4 setup script.

See the official [Geant4 post-installation guide](https://geant4.web.cern.ch/documentation/pipelines/master/ig_html/InstallationGuide/postinstall.html) for additional information.

## Configure ROOT

ROOT provides a setup script named `thisroot.sh`.

For the example ROOT installation:

```bash
source /mnt/disk01/root/bin/thisroot.sh
```

This configures the environment for ROOT tools and libraries.

The ROOT setup script should be sourced from the actual ROOT installation directory.

See the official [ROOT documentation](https://root.cern.ch/) for installation and environment details.

## Configure the Runtime Library Path

When an application uses shared libraries installed outside the system's standard library directories, Linux may need additional information to locate those libraries.

For the example NuSimG4LAr environment, the following command was used:

```bash
export LD_LIBRARY_PATH=/mnt/disk01/geant4/geant4-install/lib:/mnt/disk01/root/lib:$LD_LIBRARY_PATH
```

This adds the Geant4 and ROOT library directories to the runtime library search path.

!!! warning "Use installation-specific paths"

    Do not copy the example paths blindly. Replace them with the actual library directories of your Geant4 and ROOT installations.

## Locate the Geant4 CMake Package

CMake uses the Geant4 configuration file `Geant4Config.cmake` to locate the Geant4 installation and obtain the required build information.

The file is typically located under:

```text
<Geant4 installation>/lib/cmake/Geant4/Geant4Config.cmake
```

For the example installation:

```text
/mnt/disk01/geant4/geant4-install/lib/cmake/Geant4/Geant4Config.cmake
```

The Geant4 installation directory can be passed to CMake using the `Geant4_DIR` variable.

For more details, see the official [Geant4 CMake build instructions](https://geant4.web.cern.ch/documentation/pipelines/master/bfad_html/ForApplicationDevelopers/GettingStarted/makeFile.html).

## Locate the ROOT CMake Package

ROOT also provides CMake configuration files that allow CMake-based applications to locate its libraries and components.

For a custom installation, the ROOT CMake package is generally located within the installation tree.

For the example installation, the package location used by the project was:

```text
/mnt/disk01/root/cmake
```

The exact location can vary depending on how ROOT was installed.

## Verify the Environment

After configuring the environment, check the availability of the tools:

```bash
g++ --version
cmake --version
root-config --version
```

Check the Geant4 setup script:

```bash
ls /mnt/disk01/geant4/geant4-install/bin/geant4.sh
```

Check the ROOT setup script:

```bash
ls /mnt/disk01/root/bin/thisroot.sh
```

These commands should be adapted to the user's installation paths.

## Troubleshooting

### Geant4 CMake Package Not Found

If CMake reports that it cannot find Geant4, verify that the `Geant4Config.cmake` file exists and that the correct directory is supplied through `Geant4_DIR`.

### ROOT Configuration Not Found

If CMake cannot locate ROOT, verify that ROOT is installed correctly and that its CMake configuration files are available.

### Missing Shared Library

If the executable reports an error such as:

```text
error while loading shared libraries:
libG4processes.so: cannot open shared object file
```

the operating system cannot locate the required Geant4 shared library.

Verify the Geant4 installation path and runtime library configuration.

For the example environment, reapply:

```bash
export LD_LIBRARY_PATH=/mnt/disk01/geant4/geant4-install/lib:/mnt/disk01/root/lib:$LD_LIBRARY_PATH
```

If the problem persists, verify that the required library exists in the installation and inspect the executable's dependencies.

## Next Steps

After configuring the environment, proceed to:

- [Building the Application](building.md)
- [Running the First Simulation](first-run.md)
- [Running Simulations](../simulation/single-run.md)
