# Troubleshooting

This page describes common problems that may occur when configuring, building, running, and analyzing NuSimG4LAr.

The suggestions are intended to help identify the cause of an error before changing the project configuration.

## 1. Environment Configuration Problems

### Geant4 Libraries Cannot Be Found

A common runtime error is:

```text
error while loading shared libraries:
libG4processes.so: cannot open shared object file
```

This indicates that the dynamic linker cannot locate a required Geant4 shared library.

First, check whether the library exists in the Geant4 installation:

```bash
find /mnt/disk01/geant4/geant4-install -name "libG4processes.so"
```

If the library exists, add its containing directory to `LD_LIBRARY_PATH`:

```bash
export LD_LIBRARY_PATH=/mnt/disk01/geant4/geant4-install/lib:$LD_LIBRARY_PATH
```

The ROOT library directory may also need to be included:

```bash
export LD_LIBRARY_PATH=/mnt/disk01/root/lib:$LD_LIBRARY_PATH
```

You can combine both paths:

```bash
export LD_LIBRARY_PATH=/mnt/disk01/geant4/geant4-install/lib:/mnt/disk01/root/lib:${LD_LIBRARY_PATH:-}
```

Adjust these paths according to your installation.

To inspect the executable's shared-library dependencies, run:

```bash
ldd ./runSim
```

Look for entries marked `not found`.

### ROOT Libraries Cannot Be Found

If the executable reports a missing ROOT shared library, check that the ROOT installation is available and that its library directory is included in `LD_LIBRARY_PATH`.

For example:

```bash
export LD_LIBRARY_PATH=/mnt/disk01/root/lib:$LD_LIBRARY_PATH
```

Also verify that the ROOT installation is compatible with the environment used to build the simulation.

## 2. Build Problems

### CMake Cannot Find Geant4

If CMake reports that it cannot locate the Geant4 installation, verify the `Geant4_DIR` path.

For example:

```bash
cmake -DGeant4_DIR=/mnt/disk01/geant4/geant4-install/lib/cmake/Geant4 ..
```

Check that the directory contains the Geant4 CMake configuration files.

### Compilation Fails

If compilation fails:

1. Read the first meaningful compiler error in the build output.
2. Check that the required software dependencies are installed.
3. Verify that the CMake configuration corresponds to the intended project version.
4. Review the source files and CMake configuration for missing dependencies or incorrect paths.

After correcting the problem, rebuild the project:

```bash
cmake --build . -j4
```

Do not assume that a successful CMake configuration means that compilation has also succeeded.

### Executable Not Found

If the terminal reports:

```text
bash: ./runSim: No such file or directory
```

check the current working directory:

```bash
pwd
```

Then check whether the executable exists:

```bash
ls -l ./runSim
```

If it is missing, verify that the build completed successfully and that the executable was generated in the expected directory.

## 3. Simulation Execution Problems

### Input ROOT File Cannot Be Opened

Verify that:

- The input file exists.
- The specified path is correct.
- The file is readable.
- The file is a valid ROOT file.
- The file contains the expected gRooTracker tree and branches.

Check the file path with:

```bash
ls -lh /path/to/input.gtrac.root
```

The simulation must receive the correct input filename as its command-line argument.

### Simulation Produces No Expected Output

If the simulation finishes but the expected output files are missing:

1. Inspect the terminal messages or redirected log file.
2. Check whether the simulation reached its normal completion.
3. Verify that the output directory exists and is writable.
4. Check the recording configuration of the simulation version.
5. Confirm that the input file contains events that can be processed.

Remember that tracking and step-level output may be unavailable in configurations where the corresponding recording functionality is disabled.

### Batch Execution Stops Unexpectedly

If `run_all_neutral_current.sh` stops before processing all input files:

- Inspect the last messages displayed in the terminal.
- Review the batch log, if one was created.
- Check whether the executable encountered a runtime error.
- Verify the input paths used by the script.
- Check whether the required shared libraries are available.

After correcting the problem, identify which samples have already completed before restarting the batch.

Avoid unintentionally overwriting or duplicating previous results.

## 4. Output Data Problems

### CSV File Is Empty or Contains Only a Header

Check whether the simulation generated any corresponding records.

Also verify that:

- The simulation completed successfully.
- The input sample was processed as expected.
- The output file corresponds to the intended simulation run.
- The recording functionality was enabled when required.

### Expected Track or Step Files Are Missing

The availability of `_nt_Tracks.csv` and `_nt_TrackSteps.csv` depends on the simulation implementation and recording configuration.

Check whether the tracking-enabled configuration was used.

For further details, see [Particle Tracking and Transport Analysis](../analysis/tracking.md).

### Unexpected CSV Columns

The CSV structure may differ between project versions.

Inspect the header of the file:

```bash
head -n 1 simulation_nt_Hits.csv
```

For the recorded output structures documented in this manual, see [Simulation Outputs](../simulation/outputs.md).

## 5. Python Analysis Problems

### Python Cannot Import an Analysis Package

For example:

```text
ModuleNotFoundError: No module named 'pandas'
```

Install the missing package:

```bash
python3 -m pip install pandas
```

For the common analysis packages:

```bash
python3 -m pip install pandas numpy matplotlib seaborn
```

### CSV File Cannot Be Read

Verify the filename and path passed to `pandas.read_csv()`.

For example:

```python
import pandas as pd

hits = pd.read_csv("simulation_nt_Hits.csv")

print(hits.head())
```

Check that the CSV file exists in the current working directory or provide its full path.

### Plot Does Not Display Correctly

Check that:

- The selected columns exist.
- The data contain valid numerical values.
- The appropriate plotting library is installed.
- The correct output file was loaded.
- The selected event or track actually exists in the dataset.

For trajectory plots, remember that the track-step CSV file is required.

## 6. General Diagnostic Commands

The following Linux commands are useful when investigating problems:

| Command | Purpose |
|---|---|
| `pwd` | Check the current working directory. |
| `ls -lh` | Inspect files and file sizes. |
| `find` | Locate files and directories. |
| `ldd ./runSim` | Inspect shared-library dependencies. |
| `echo $LD_LIBRARY_PATH` | Display configured library paths. |
| `head` | Inspect the beginning of a file. |
| `tail` | Inspect the end of a log file. |
| `grep` | Search for error messages in logs. |
| `df -h` | Check available disk space. |

For example, search a simulation log for common error messages:

```bash
grep -iE "error|fatal|not found|failed" simulation.log
```

## 7. Reporting a Problem

When reporting a problem with NuSimG4LAr, include as much relevant information as possible:

- Project version or configuration used.
- Geant4 and ROOT versions.
- Operating system.
- Command used to run the simulation.
- Input filename.
- Complete error message.
- Relevant terminal output or log file.
- Whether the executable was built successfully.

This information makes it easier to reproduce and investigate the problem.

## Related Pages

- [Requirements](../getting-started/requirements.md)
- [Environment Setup](../getting-started/environment.md)
- [Building the Project](../getting-started/building.md)
- [Running a Single Simulation](../simulation/single-run.md)
- [Running Batch Simulations](../simulation/batch-runs.md)
- [Simulation Outputs](../simulation/outputs.md)
- [Command Reference](commands.md)
