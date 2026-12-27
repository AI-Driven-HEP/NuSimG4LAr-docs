# Running the First Simulation

This page explains how to execute NuSimG4LAr for the first time using a GENIE gRooTracker ROOT input file.

The purpose of this procedure is to verify that the application can read the input data, initialize Geant4, simulate the selected events, and produce the expected output.

## Prerequisites

Before running the simulation, ensure that:

- NuSimG4LAr has been compiled successfully.
- Geant4 and ROOT are installed and configured.
- The runtime environment can locate the required shared libraries.
- A valid GENIE gRooTracker ROOT input file is available.
- The input file contains the event information expected by the application.

See:

- [Software Requirements](requirements.md)
- [Environment Setup](environment.md)
- [Building the Application](building.md)

## Input File

NuSimG4LAr uses GENIE ROOT event files as simulation input.

A typical input filename may look like:

```text
NCDIS_Ar40_0p2_0p4GeV.gtrac.root
```

The filename convention indicates the interaction sample, argon target, and neutrino energy range.

The actual event information is stored in the ROOT file, including the `gRooTracker` tree and particle records.

See [GENIE Input Data](../simulation/input-data.md) for details.

## Prepare the Runtime Environment

For the example development environment, configure Geant4 and ROOT:

```bash
source /mnt/disk01/geant4/geant4-install/bin/geant4.sh
source /mnt/disk01/root/bin/thisroot.sh

export LD_LIBRARY_PATH=/mnt/disk01/geant4/geant4-install/lib:/mnt/disk01/root/lib:$LD_LIBRARY_PATH
```

These paths are installation-specific. Replace them with the paths used on your system.

## Run the Executable

Navigate to the directory containing the compiled application:

```bash
cd /mnt/disk01/geant4/projects/numu_WithoutTrack/build-cmake
```

Run the application by passing the GENIE input file as a command-line argument:

```bash
./runSim /path/to/input.gtrac.root
```

Replace `/path/to/input.gtrac.root` with the actual location of the GENIE input file.

For example:

```bash
./runSim ../build/Input_NC_GTRAC/NCDIS/NCDIS_Ar40_0p2_0p4GeV.gtrac.root
```

This example assumes the input file is located in the corresponding project input directory.

!!! note "Command-line interface"

    The application is designed to receive the GENIE input ROOT filename as an argument. The number of events processed and the output configuration depend on the implementation of the simulation application.

## Simulation Execution

During execution, the application initializes Geant4 and processes the selected events.

The simulation may print status messages describing initialization, event processing, and completion.

The runtime duration depends on:

- Number of input events
- Particle multiplicity
- Particle energies
- Physics configuration
- Detector geometry
- Available CPU resources

For large event samples, execution may take substantially longer than a small test run.

## Verify the Simulation Result

After execution, inspect the output directory configured by the application.

For the previously used project, simulation outputs were organized under:

```text
build/Simulated/
```

Depending on the application version and run configuration, the output may contain CSV files, log files, completion markers, or other simulation records.

A successful run should be verified by checking:

- The application terminates without fatal errors.
- The output files are created in the expected location.
- The output files contain the expected data.
- The number of processed events is consistent with the input and application configuration.
- The output is suitable for subsequent analysis.

Do not rely only on the presence of an output file to establish that the simulation completed correctly.

## Troubleshooting

### Input File Cannot Be Opened

Verify that:

- The ROOT input file exists.
- The supplied path is correct.
- The file is readable.
- The file contains the expected `gRooTracker` tree.

### Missing Geant4 Shared Library

If the executable reports an error such as:

```text
libG4processes.so: cannot open shared object file
```

configure the runtime library environment as described in [Environment Setup](environment.md).

### Simulation Terminates Unexpectedly

Check the terminal output for Geant4 errors or application exceptions.

Verify that the input file is valid and that the application is configured to read the event structure it contains.

### Output Files Are Missing

Check the output directory and review the application run log.

Confirm that the simulation completed and that the output configuration is consistent with the application version.

## Next Steps

After verifying the first simulation, proceed to:

- [GENIE Input Data](../simulation/input-data.md)
- [Running a Single Simulation](../simulation/single-run.md)
- [Batch Simulation](../simulation/batch-runs.md)
- [Simulation Outputs](../simulation/outputs.md)
