# Simulation Outputs

This page describes the output files produced by NuSimG4LAr and explains the information recorded during a simulation run.

The output data can be used to study detector energy deposition, particle properties, particle trajectories, and the overall simulation performance.

## Output Directory Structure

In the current project setup, simulation results are organized under:

```text
build/
└── Simulated/
    ├── NCDIS/
    ├── NCEL/
    ├── NCMEC/
    └── NCRES/
```

Each directory contains the results associated with the corresponding neutral-current interaction category.

The output filenames are generally based on the input GENIE sample name.

## Main Output Files

The following files have been observed in the project's simulation output:

| File | Description |
|---|---|
| `.SUCCESS` | Indicates successful completion of the corresponding simulation run. |
| `_ScreenOutput.txt` | Contains terminal output and simulation messages. |
| `_nt_Hits.csv` | Stores detector hit information. |
| `_nt_Tracks.csv` | Stores particle and track information. |
| `_nt_TrackSteps.csv` | Stores step-by-step particle transport information. |

The exact files produced may depend on the simulation version and its output configuration.

## Hit Data

The hit CSV file contains information about energy deposition in the detector.

Its recorded columns are:

```text
EventID,TrackID,PDG,X,Y,Z,Edep
```

The columns represent:

| Column | Description |
|---|---|
| EventID | Geant4 event identifier. |
| TrackID | Identifier of the particle track associated with the hit. |
| PDG | PDG code of the particle. |
| X, Y, Z | Position coordinates associated with the hit. |
| Edep | Energy deposited in the hit. |

This information can be used to study the spatial distribution of energy deposition and identify which particles contribute to detector signals.

## Track Data

The track CSV file records information about particles transported by Geant4.

The recorded columns include:

```text
EventID
GenieEntry
GenieIndex
GenieStatus
PrimaryTrackID
GeniePDG
GeniePx_GeV
GeniePy_GeV
GeniePz_GeV
GenieE_GeV
TrackID
ParentID
PDG
ParticleName
CreatorProcess
StartX_mm
StartY_mm
StartZ_mm
StartKE_MeV
EndX_mm
EndY_mm
EndZ_mm
EndKE_MeV
TrackStatus
EndProcess
```

The track information can be used to investigate:

- The relationship between GENIE particles and Geant4 tracks.
- Particle identities and PDG codes.
- Parent–daughter relationships.
- Initial and final particle positions.
- Initial and final kinetic energies.
- Particle termination status and the process responsible for track termination.

## Track Step Data

The track-step CSV file provides more detailed information about the particle transport process.

Its recorded columns include:

```text
EventID
GenieEntry
GenieIndex
PrimaryTrackID
TrackID
ParentID
PDG
StepNumber
PreX_mm
PreY_mm
PreZ_mm
PostX_mm
PostY_mm
PostZ_mm
PreKE_MeV
PostKE_MeV
Edep_MeV
StepLength_mm
Material
Volume
ProcessDefinedStep
```

Each record represents a Geant4 step.

This information is useful for studying:

- Particle trajectories through the detector.
- Changes in particle kinetic energy.
- Energy deposition along particle paths.
- Step lengths and detector materials.
- Physical processes responsible for individual steps.

## Understanding the Different Simulation Configurations

NuSimG4LAr has been developed in different configurations.

The standard `numu_WithoutTrack` project and the separate `FullTrack` project should not be assumed to have identical recording behaviour.

The availability and level of detail of track and step information depend on the implementation and configuration used for a particular run.

When comparing simulation results, always identify which version produced the output files.

## Using the Output Data

The CSV files can be analyzed using Python, ROOT, or other scientific data-analysis tools.

Examples of possible analyses include:

- Counting particles by PDG code.
- Studying energy deposition distributions.
- Comparing detector responses between interaction channels.
- Examining particle production and secondary-particle contributions.
- Reconstructing particle trajectories when suitable tracking data are available.

See the Analysis section for further information about processing and visualizing the simulation results.

## Important Notes

- The output files correspond to the events processed from the selected GENIE input sample.
- The meaning of an event identifier should be interpreted in the context of the corresponding simulation run.
- Track and step records provide different levels of information and should not be treated as interchangeable.
- Always check the output configuration and the simulation version before assuming that a particular file will be generated.
- Preserve the original output files when performing additional analysis.

## Related Pages

- [GENIE Input Data](input-data.md)
- [Running a Single Simulation](single-run.md)
- [Batch Simulations](batch-runs.md)
- [CSV Data Analysis](../analysis/csv-data.md)
- [Tracking Information](../analysis/tracking.md)
- [Visualization](../analysis/visualization.md)
