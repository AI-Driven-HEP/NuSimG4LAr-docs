# Command Reference

This page provides a quick reference to commonly used commands for building, running, and analyzing NuSimG4LAr.

The commands are grouped by task. Replace example paths with the actual locations used in your installation.

## 1. Environment Configuration

### Configure the Geant4 Runtime Environment

For installations where Geant4 libraries are not automatically available:

```bash
export LD_LIBRARY_PATH=/mnt/disk01/geant4/geant4-install/lib:$LD_LIBRARY_PATH
```

### Configure ROOT Libraries

For the ROOT installation used in the example project:

```bash
export LD_LIBRARY_PATH=/mnt/disk01/root/lib:$LD_LIBRARY_PATH
```

Both libraries can be added in one command:

```bash
export LD_LIBRARY_PATH=/mnt/disk01/geant4/geant4-install/lib:/mnt/disk01/root/lib:$LD_LIBRARY_PATH
```

Adjust the paths according to your installation.

## 2. Building the Project

### Navigate to the Build Directory

```bash
cd /path/to/numu_WithoutTrack/build-cmake
```

### Configure with CMake

```bash
cmake -DGeant4_DIR=/path/to/geant4-install/lib/cmake/Geant4 ..
```

The Geant4 path must point to the directory containing the Geant4 CMake configuration.

### Compile the Project

```bash
cmake --build . -j4
```

### Check the Executable

```bash
ls -l runSim
```

## 3. Running a Single Simulation

From the directory containing `runSim`:

```bash
./runSim /path/to/input.gtrac.root
```

Example:

```bash
./runSim ../build/Input_NC_GTRAC/NCDIS/NCDIS_Ar40_0p2_0p4GeV.gtrac.root
```

### Save Terminal Output to a Log

```bash
./runSim /path/to/input.gtrac.root > simulation.log 2>&1
```

## 4. Running Batch Simulations

From the directory containing the batch script:

```bash
bash ./run_all_neutral_current.sh
```

To display the terminal output while saving it:

```bash
set -o pipefail
bash ./run_all_neutral_current.sh 2>&1 | tee batch_run.log
```

The script processes the input samples according to its configured paths and execution settings.

## 5. Inspecting Input and Output Files

### List GENIE Input Files

```bash
find ../build/Input_NC_GTRAC -type f -name "*.gtrac.root"
```

### List Simulation Output Files

```bash
find ../build/Simulated -type f
```

### Inspect a CSV File

```bash
head -n 10 simulation_nt_Hits.csv
```

### Count CSV Records

```bash
wc -l simulation_nt_Hits.csv
```

Remember that the CSV header is included in this line count.

### Inspect a Simulation Status File

```bash
cat simulation.SUCCESS
```

The `.SUCCESS` extension is used by the project to identify successful simulation completion.

## 6. Python Data Analysis

### Install Common Analysis Packages

```bash
python3 -m pip install pandas numpy matplotlib seaborn
```

### Start Python

```bash
python3
```

### Start a Python Script

```bash
python3 analysis.py
```

### Read a CSV File with Pandas

```python
import pandas as pd

hits = pd.read_csv("simulation_nt_Hits.csv")

print(hits.head())
print(hits.info())
```

## 7. Useful Linux Commands

| Command | Purpose |
|---|---|
| `pwd` | Display the current working directory. |
| `ls -l` | List files and permissions. |
| `find` | Search for files and directories. |
| `head` | Display the first lines of a file. |
| `tail` | Display the last lines of a file. |
| `grep` | Search for text in files. |
| `wc -l` | Count lines in a file. |
| `chmod +x` | Make a script executable. |
| `ldd` | Inspect an executable's shared-library dependencies. |

For example, check the shared-library dependencies of the simulation executable:

```bash
ldd ./runSim
```

This can help identify missing Geant4 or ROOT shared libraries.

## Important Notes

- Run commands from the appropriate working directory because relative paths depend on the current directory.
- Installation paths shown above are examples based on one project setup and may need adjustment.
- The batch script must be executed from a directory compatible with its configured paths.
- The Python examples assume that the required analysis packages are installed.
- Some output files are available only in the corresponding recording-enabled simulation configuration.

## Related Pages

- [Requirements](../getting-started/requirements.md)
- [Environment Setup](../getting-started/environment.md)
- [Building the Project](../getting-started/building.md)
- [Running a Single Simulation](../simulation/single-run.md)
- [Running Batch Simulations](../simulation/batch-runs.md)
- [Simulation Outputs](../simulation/outputs.md)
- [CSV Data Analysis](../analysis/csv-data.md)
