# Running Batch Simulations

NuSimG4LAr supports batch execution, allowing multiple GENIE gRooTracker ROOT input files to be processed sequentially using an execution script.

Batch processing is useful when studying several neutrino interaction channels and energy ranges without manually launching each simulation.

## Overview

The project includes a shell script named:

```text
run_all_neutral_current.sh
```

This script automates the execution of the simulation for the configured neutral-current GENIE input samples.

The samples are organized into four interaction categories:

- NCDIS — Neutral-current deep inelastic scattering
- NCEL — Neutral-current elastic scattering
- NCMEC — Neutral-current meson-exchange-current interactions
- NCRES — Neutral-current resonance interactions

The exact input files processed depend on the input directory contents and the script configuration.

## Before Running

Before starting a batch:

- Make sure NuSimG4LAr has been built successfully.
- Verify that the Geant4 and ROOT runtime environments are configured.
- Confirm that the `runSim` executable is available.
- Check that the input ROOT files are present in the expected directories.
- Test at least one input file with a single simulation run.

See [Running a Single Simulation](single-run.md) for instructions on testing an individual input file.

## Input Directory Structure

In the current project setup, the GENIE input files are organized as follows:

```text
Input_NC_GTRAC/
├── NCDIS/
├── NCEL/
├── NCMEC/
└── NCRES/
```

Each category directory contains the corresponding gRooTracker ROOT files for the selected neutrino energy ranges.

## Executing the Batch Script

Navigate to the project directory containing `run_all_neutral_current.sh`.

First, verify that the script is available:

```bash
ls -l run_all_neutral_current.sh
```

Run the batch:

```bash
bash ./run_all_neutral_current.sh
```

The script executes the simulations according to its configured input paths and execution settings.

**Important:** The script may use paths relative to its working directory. Follow the directory assumptions in the script when launching it.

## Saving the Terminal Output

You can save the terminal messages to a log file while also displaying them:

```bash
set -o pipefail
bash ./run_all_neutral_current.sh 2>&1 | tee batch_run.log
```

The resulting `batch_run.log` file provides a record of the batch execution messages and can help identify errors.

## Output Organization

In the current project layout, simulation results are stored under:

```text
build/
└── Simulated/
    ├── NCDIS/
    ├── NCEL/
    ├── NCMEC/
    └── NCRES/
```

The exact output files depend on the simulation version and its recording configuration.

For details about individual output files, see [Simulation Outputs](outputs.md).

## Monitoring Batch Execution

During batch execution, monitor the terminal or log file for:

- Simulation initialization messages
- Input filenames being processed
- Event-processing messages
- Successful completion messages
- Error messages or failed simulation runs

After execution, inspect the output directories and verify that the expected results were produced.

Do not assume that the entire batch completed successfully just because the shell script finished. Check the logs and the output files.

## Troubleshooting

### Permission Denied

If the script cannot be executed directly, run it using Bash:

```bash
bash ./run_all_neutral_current.sh
```

### Missing Geant4 Shared Libraries

If the simulation executable reports an error such as:

```text
error while loading shared libraries: libG4processes.so
```

check the Geant4 installation and the runtime library configuration.

See [Environment Setup](../getting-started/environment.md).

### Input Files Not Found

Verify that the input directories exist and that the paths used by the batch script match the actual directory structure.

### Empty or Incomplete Output

Check the terminal messages and batch log for failed simulation runs.

Also verify that the output directory is writable and that the individual input files can be processed successfully.

### Batch Stops Before Completion

Investigate the last error message in the terminal output or log file.

After correcting the problem, verify which samples have already completed before restarting the batch. Avoid unintentionally overwriting or duplicating previous results.

## Related Pages

- [GENIE Input Data](input-data.md)
- [Running a Single Simulation](single-run.md)
- [Simulation Outputs](outputs.md)
- [Troubleshooting](../reference/troubleshooting.md)
