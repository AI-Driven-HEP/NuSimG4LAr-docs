# CSV Data Analysis

NuSimG4LAr produces CSV files that can be used to analyze the results of Geant4 simulations.

These files provide structured information about detector hits, particle tracks, and individual transport steps, depending on the simulation configuration.

This page introduces practical approaches to inspecting and analyzing these datasets.

## Available CSV Files

The main CSV files are:

| File | Information |
|---|---|
| `_nt_Hits.csv` | Detector hit and energy-deposition information |
| `_nt_Tracks.csv` | Particle and track information, when tracking output is enabled |
| `_nt_TrackSteps.csv` | Step-by-step particle transport information, when step recording is enabled |

For the complete column descriptions, see [Simulation Outputs](../simulation/outputs.md).

## Required Python Packages

Python is a convenient tool for analyzing simulation output.

The following packages are commonly used:

- **Pandas:** Reading, filtering, and summarizing CSV data.
- **NumPy:** Numerical calculations and array operations.
- **Matplotlib:** Creating scientific plots.
- **Seaborn:** Statistical data visualization.

Install the packages with:

```bash
python3 -m pip install pandas numpy matplotlib seaborn
```

The packages can also be installed through your Linux distribution's package manager or a Python virtual environment.

## Reading a CSV File

Use Pandas to load a simulation output file:

```python
import pandas as pd

file_path = "path/to/simulation_nt_Hits.csv"

hits = pd.read_csv(file_path)

print(hits.head())
print(hits.info())
print(hits.describe())
```

The `head()` method displays the first rows, while `info()` and `describe()` provide useful information about the dataset.

## Inspecting Particle Types

The hit CSV file contains a `PDG` column identifying the particle associated with each hit.

You can count the records associated with each PDG code:

```python
pdg_counts = hits["PDG"].value_counts().sort_index()

print(pdg_counts)
```

To inspect the different particle types in the dataset:

```python
unique_pdgs = sorted(hits["PDG"].dropna().unique())

print("PDG codes found:")
print(unique_pdgs)
```

PDG codes can be used to identify particle species and investigate their contributions to the simulated detector response.

## Analyzing Energy Deposition

The hit dataset contains an `Edep` column describing the deposited energy associated with each recorded hit.

For example, the following code calculates the total recorded energy deposition:

```python
total_edep = hits["Edep"].sum()

print(f"Total recorded energy deposition: {total_edep}")
```

You can also calculate the distribution of energy deposition:

```python
import matplotlib.pyplot as plt

plt.hist(hits["Edep"].dropna(), bins=50)

plt.xlabel("Energy deposition")
plt.ylabel("Number of hits")
plt.title("Energy Deposition Distribution")

plt.tight_layout()
plt.show()
```

The energy units should be interpreted according to the simulation output implementation.

## Event-Level Analysis

The `EventID` column allows hit records to be grouped by Geant4 event.

For example, calculate the number of hit records associated with each event:

```python
hits_per_event = hits.groupby("EventID").size()

print(hits_per_event)
```

You can also calculate the total recorded energy deposition per event:

```python
energy_per_event = hits.groupby("EventID")["Edep"].sum()

print(energy_per_event)
```

These summaries can help compare the detector response across simulated events.

## Comparing Interaction Channels

The output directories are organized by neutral-current interaction category:

```text
Simulated/
├── NCDIS/
├── NCEL/
├── NCMEC/
└── NCRES/
```

This organization makes it possible to analyze each interaction category separately and compare their results.

For a comparison, use consistent selection criteria, binning, and normalization across the input samples.

When comparing different samples, also take into account the number of generated and successfully processed events.

## Working with Track and Step Data

When tracking information is available, the corresponding CSV files can be loaded in the same way:

```python
tracks = pd.read_csv("path/to/simulation_nt_Tracks.csv")

steps = pd.read_csv("path/to/simulation_nt_TrackSteps.csv")
```

Track data can be used to study particle properties and parent–daughter relationships.

Step data can be used to investigate particle transport, energy changes, and energy deposition along particle paths.

These datasets are available only when the corresponding recording functionality is enabled in the simulation version being used.

See [Tracking Information](tracking.md) for further details.

## Visualization and Further Analysis

After loading and processing the CSV data, Python can be used to produce:

- Energy-deposition histograms
- Particle multiplicity distributions
- PDG-code frequency distributions
- Event-level summaries
- Comparisons between interaction channels
- Spatial distributions of detector hits

See [Visualization](visualization.md) for examples of graphical presentation of simulation results.

## Important Notes

- Check the CSV column names before writing analysis scripts.
- Confirm the units of physical quantities before performing calculations or comparisons.
- Distinguish between hit records, track records, and track-step records.
- Check whether all expected events were successfully processed.
- Apply consistent analysis and normalization procedures when comparing different samples.
- Keep the original simulation outputs unchanged and save processed data separately.

## Related Pages

- [Simulation Outputs](../simulation/outputs.md)
- [Tracking Information](tracking.md)
- [Visualization](visualization.md)
