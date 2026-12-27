# Visualization of Simulation Results

Visualization is an important part of analyzing NuSimG4LAr simulation data. Graphical representations make it easier to understand particle transport, detector energy deposition, and differences between neutrino interaction channels.

This page introduces some approaches to visualizing the CSV output produced by the simulation.

## Required Python Packages

The examples use the following Python packages:

- **Pandas:** Loading and processing CSV files.
- **NumPy:** Numerical calculations and array operations.
- **Matplotlib:** Creating two-dimensional and three-dimensional plots.

Install them using:

```bash
python3 -m pip install pandas numpy matplotlib
```

## Visualizing Detector Hits

The `_nt_Hits.csv` file contains the positions and energy-deposition information associated with detector hits.

The `X`, `Y`, and `Z` columns describe hit positions, while `Edep` contains the corresponding deposited energy.

### Two-Dimensional Hit Distribution

The following example plots the hit positions in the X–Y plane:

```python
import pandas as pd
import matplotlib.pyplot as plt

hits = pd.read_csv("simulation_nt_Hits.csv")

plt.figure(figsize=(8, 6))

plt.scatter(
    hits["X"],
    hits["Y"],
    c=hits["Edep"],
    cmap="viridis",
    s=5
)

plt.xlabel("X [mm]")
plt.ylabel("Y [mm]")
plt.title("Detector Hit Distribution (X-Y)")
plt.colorbar(label="Energy Deposition")

plt.tight_layout()
plt.show()
```

The color scale represents the recorded energy deposition associated with each hit.

### Three-Dimensional Hit Distribution

A three-dimensional scatter plot can provide a spatial representation of the detector hits:

```python
import pandas as pd
import matplotlib.pyplot as plt

hits = pd.read_csv("simulation_nt_Hits.csv")

fig = plt.figure(figsize=(10, 8))
ax = fig.add_subplot(111, projection="3d")

scatter = ax.scatter(
    hits["X"],
    hits["Y"],
    hits["Z"],
    c=hits["Edep"],
    cmap="viridis",
    s=5
)

ax.set_xlabel("X [mm]")
ax.set_ylabel("Y [mm]")
ax.set_zlabel("Z [mm]")
ax.set_title("Three-Dimensional Detector Hit Distribution")

fig.colorbar(scatter, ax=ax, label="Energy Deposition")

plt.tight_layout()
plt.show()
```

This plot can be used to examine the spatial distribution of recorded detector hits.

## Visualizing Energy Deposition

Energy-deposition distributions can be studied using histograms.

For example:

```python
import pandas as pd
import matplotlib.pyplot as plt

hits = pd.read_csv("simulation_nt_Hits.csv")

plt.figure(figsize=(8, 6))

plt.hist(
    hits["Edep"].dropna(),
    bins=50,
    edgecolor="black"
)

plt.xlabel("Energy Deposition")
plt.ylabel("Number of Hits")
plt.title("Energy Deposition Distribution")

plt.tight_layout()
plt.show()
```

The resulting histogram shows how the recorded energy-deposition values are distributed among the hit records.

The physical units must be interpreted according to the simulation output implementation.

## Visualizing Particle Trajectories

When tracking output is enabled, the `_nt_TrackSteps.csv` file can be used to reconstruct recorded particle paths.

Each step contains the particle positions before and after the step.

The following example plots the trajectory of one selected track in three dimensions:

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

steps = pd.read_csv("simulation_nt_TrackSteps.csv")

event_id = 0
track_id = 1

track_steps = steps[
    (steps["EventID"] == event_id) &
    (steps["TrackID"] == track_id)
].sort_values("StepNumber")

if track_steps.empty:
    raise ValueError("No step records found for the selected event and track.")

pre_positions = track_steps[
    ["PreX_mm", "PreY_mm", "PreZ_mm"]
].to_numpy()

last_post_position = track_steps[
    ["PostX_mm", "PostY_mm", "PostZ_mm"]
].to_numpy()[-1]

trajectory = np.vstack([
    pre_positions,
    last_post_position
])

fig = plt.figure(figsize=(10, 8))
ax = fig.add_subplot(111, projection="3d")

ax.plot(
    trajectory[:, 0],
    trajectory[:, 1],
    trajectory[:, 2],
    marker=".",
    linewidth=1
)

ax.set_xlabel("X [mm]")
ax.set_ylabel("Y [mm]")
ax.set_zlabel("Z [mm]")
ax.set_title(f"Particle Trajectory: Event {event_id}, Track {track_id}")

plt.tight_layout()
plt.show()
```

This example displays the recorded path of a selected Geant4 track. The event and track identifiers should be changed to match the available data.

## Visualizing Multiple Tracks

The tracking data can also be used to compare several particle trajectories within one event.

For example:

```python
import pandas as pd
import matplotlib.pyplot as plt

steps = pd.read_csv("simulation_nt_TrackSteps.csv")

event_id = 0

event_steps = steps[
    steps["EventID"] == event_id
]

fig = plt.figure(figsize=(10, 8))
ax = fig.add_subplot(111, projection="3d")

for track_id, track_data in event_steps.groupby("TrackID"):
    track_data = track_data.sort_values("StepNumber")

    positions = track_data[
        ["PreX_mm", "PreY_mm", "PreZ_mm"]
    ].to_numpy()

    last_position = track_data[
        ["PostX_mm", "PostY_mm", "PostZ_mm"]
    ].to_numpy()[-1]

    trajectory = pd.DataFrame(
        positions.tolist() + [last_position.tolist()]
    ).to_numpy()

    ax.plot(
        trajectory[:, 0],
        trajectory[:, 1],
        trajectory[:, 2],
        linewidth=1,
        label=f"Track {track_id}"
    )

ax.set_xlabel("X [mm]")
ax.set_ylabel("Y [mm]")
ax.set_zlabel("Z [mm]")
ax.set_title(f"Particle Trajectories - Event {event_id}")

plt.tight_layout()
plt.show()
```

For events containing many tracks, displaying all trajectories may produce a crowded plot. Selecting specific particle types or track identifiers can make the visualization easier to interpret.

## Comparing Interaction Channels

NuSimG4LAr processes several neutral-current interaction categories:

- NCDIS
- NCEL
- NCMEC
- NCRES

Their simulation outputs can be analyzed and compared using common plotting procedures.

Examples of useful comparisons include:

- Energy-deposition distributions.
- Number of recorded hits per event.
- Particle multiplicities.
- Particle-type distributions.
- Spatial distributions of detector hits.

When comparing different samples, use consistent binning, selection criteria, and normalization where appropriate.

## Saving Figures

Plots can be saved as image files for reports, presentations, and further documentation.

For example:

```python
plt.savefig(
    "simulation_plot.png",
    dpi=300,
    bbox_inches="tight"
)
```

This command should be executed before `plt.show()` when using the corresponding figure.

## Important Notes

- Hit-level visualizations can be produced using the standard hit CSV output.
- Detailed particle trajectory visualizations require the corresponding tracking and step-level output.
- Position values in the examples are expressed in millimetres according to the recorded column names.
- Check the units and physical meaning of each quantity before interpreting a plot.
- A trajectory reconstructed from step records represents the recorded Geant4 transport path.
- Large datasets may require filtering or sampling to produce readable plots.
- Save analysis figures separately from the original simulation output files.

## Related Pages

- [Simulation Outputs](../simulation/outputs.md)
- [CSV Data Analysis](csv-data.md)
- [Particle Tracking and Transport Analysis](tracking.md)
