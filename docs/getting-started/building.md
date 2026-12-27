# Building the Application

This page describes how to configure and compile NuSimG4LAr using CMake.

The application uses Geant4 for particle transport simulation and ROOT for reading GENIE event records. Both packages must be installed and accessible to the build system before compilation.

## Build System

NuSimG4LAr uses CMake to configure the application build.

The build process consists of the following stages:

1. Locate the application source directory.
2. Locate the Geant4 installation and its CMake configuration.
3. Configure the build directory.
4. Generate the build system.
5. Compile and link the application.
6. Verify that the executable was created successfully.

Geant4 provides a CMake configuration package that allows applications to locate its headers and libraries through `find_package(Geant4 REQUIRED)`.

For further details, consult the official [Geant4 Application Developer Guide](https://geant4.web.cern.ch/documentation/pipelines/master/bfad_html/ForApplicationDevelopers/GettingStarted/makeFile.html).

## Project Directory

The following example uses the previously developed NuSimG4LAr project:

```text
/mnt/disk01/geant4/projects/numu_WithoutTrack
```

The project contains the application source files and the build-related directories.

A typical arrangement is:

```text
numu_WithoutTrack/
├── CMakeLists.txt
├── main.cc
├── DetectorConstruction.*
├── ActionInitialization.*
├── PrimaryGeneratorAction.*
├── RunAction.*
├── EventAction.*
├── SteppingAction.*
│
├── build/
│   ├── Input_NC_GTRAC/
│   └── Simulated/
│
└── build-cmake/
    └── runSim
```

The exact source files and directory organization may differ between project versions.

## Configure the Environment

Before building, configure the Geant4 and ROOT environment.

For the example installation:

```bash
source /mnt/disk01/geant4/geant4-install/bin/geant4.sh
source /mnt/disk01/root/bin/thisroot.sh

export LD_LIBRARY_PATH=/mnt/disk01/geant4/geant4-install/lib:/mnt/disk01/root/lib:$LD_LIBRARY_PATH
```

For details, see [Environment Setup](environment.md).

## Create the Build Directory

A separate build directory is used to keep generated CMake files and compilation products apart from the application source files.

Navigate to the project directory:

```bash
cd /mnt/disk01/geant4/projects/numu_WithoutTrack
```

Create the build directory if it does not already exist:

```bash
mkdir -p build-cmake
```

Enter the build directory:

```bash
cd build-cmake
```

## Configure CMake

Configure the application by pointing CMake to the Geant4 installation and the project source directory.

```bash
cmake \
  -DGeant4_DIR=/mnt/disk01/geant4/geant4-install/lib/cmake/Geant4 \
  ..
```

The `Geant4_DIR` variable points to the directory containing `Geant4Config.cmake`.

The `..` argument identifies the source directory, which is the parent directory in this example.

If the application also requires a custom ROOT installation, its location must be provided through the configuration used by the project.

!!! note "ROOT configuration"

    The exact ROOT-related CMake options depend on the application's `CMakeLists.txt`. Use the options defined by the project rather than assuming that every ROOT installation is discovered in the same way.

## Compile the Application

After CMake successfully generates the build system, compile the application:

```bash
cmake --build . -j4
```

The `-j4` option allows up to four compilation jobs to run in parallel.

The number of parallel jobs can be adjusted according to the available CPU resources.

## Verify the Build

After successful compilation, verify that the executable exists.

For the example project:

```bash
ls -l runSim
```

The expected executable is:

```text
build-cmake/runSim
```

If the executable is missing, review the CMake configuration and compilation output for errors.

## Common Build Errors

### Geant4Config.cmake Not Found

If CMake cannot locate Geant4, verify that the `Geant4_DIR` path points to the directory containing:

```text
Geant4Config.cmake
```

The standard Geant4 CMake configuration is commonly installed under:

```text
<Geant4 installation>/lib/cmake/Geant4
```

See the official [Geant4 CMake build documentation](https://geant4.web.cern.ch/documentation/pipelines/master/bfad_html/ForApplicationDevelopers/GettingStarted/makeFile.html).

### ROOT Not Found

If ROOT-related configuration fails, verify that the ROOT installation is available and that its CMake package can be located.

The required ROOT configuration depends on the application's CMake setup.

### Compilation Errors

If compilation fails:

- Check the compiler version.
- Confirm that Geant4 and ROOT are installed correctly.
- Review the first meaningful compiler error.
- Verify that the application source files are complete.
- Check whether the project requires additional libraries or CMake options.

### Executable Cannot Find Shared Libraries

A successful build does not guarantee that the executable can run.

If the runtime reports a missing Geant4 or ROOT shared library, see [Environment Setup](environment.md#configure-the-runtime-library-path).

## Next Steps

After compiling the application, proceed to:

- [Running the First Simulation](first-run.md)
- [Running a Single Simulation](../simulation/single-run.md)
- [Batch Simulation](../simulation/batch-runs.md)
