# Running a Single Simulation

This page explains how to run NuSimG4LAr with a single GENIE gRooTracker ROOT input file.

## Overview

The simulation executable reads a GENIE ROOT file, processes its neutrino interaction events, and transports the generated particles through the Geant4 liquid argon environment.

A single run is useful for:

- Testing an input sample
- Checking the simulation environment
- Inspecting a particular interaction channel
- Validating the output before launching a large batch

## Before You Run

Make sure that:

- NuSimG4LAr has been successfully built.
- Geant4 and ROOT environment variables are configured.
- The executable `runSim` is available.
- The GENIE input ROOT file exists and has the expected format.

See [Requirements](../getting-started/requirements.md), [Environment Setup](../getting-started/environment.md), and [Building the Project](../getting-started/building.md) for details.

## Running the Simulation

The executable accepts the input ROOT file as a command-line argument.

General syntax:

```bash
./runSim /path/to/input.gtrac.root
```

For example, from the `build-cmake` directory:

```bash
./runSim ../build/Input_NC_GTRAC/NCDIS/NCDIS_Ar40_0p2_0p4GeV.gtrac.root
```

Replace the example filename with the input sample you want to process.

## Monitoring the Run

The simulation writes messages to the terminal while Geant4 processes the events.

You can redirect the terminal output to a log file:

```bash
./runSim ../build/Input_NC_GTRAC/NCDIS/NCDIS_Ar40_0p2_0p4GeV.gtrac.root \
    > simulation.log 2>&1
```

The log can be inspected later to review the run messages and identify possible errors.

## Checking the Results

After the run finishes, inspect the configured output directory.

Depending on the project version and output configuration, the simulation may produce files such as:

- Hit-level CSV data
- Track-level CSV data, if track recording is enabled
- Step-level CSV data, if step recording is enabled
- Run logs or status files

See [Simulation Outputs](outputs.md) for details about the output files and their contents.

## Troubleshooting

### Executable Not Found

Check that the project has been built and that you are running the command from the correct directory.

### Missing Geant4 Shared Libraries

If the executable reports an error such as:

```text
error while loading shared libraries: libG4processes.so
```

configure the Geant4 library environment and verify that the installation's library directory is included in `LD_LIBRARY_PATH`.

See [Environment Setup](../getting-started/environment.md).

### Input File Not Found

Check the input file path. Relative paths are interpreted from the current working directory.

### Unexpected or Empty Output

Verify that the input ROOT file contains the expected gRooTracker tree and that the simulation completed successfully.

## Related Pages

- [GENIE Input Data](input-data.md)
- [First Simulation Run](../getting-started/first-run.md)
- [Batch Simulations](batch-runs.md)
- [Simulation Outputs](outputs.md)
