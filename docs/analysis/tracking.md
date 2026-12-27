# Particle Tracking and Transport Analysis

NuSimG4LAr includes a particle-tracking configuration that records detailed information about particle trajectories and transport processes inside the liquid argon environment.

This information provides a more detailed view of what happens to the primary particles generated from GENIE events and the secondary particles produced during Geant4 interactions.

## Tracking Configuration

The project has been developed in different configurations.

The standard `numu_WithoutTrack` configuration focuses on detector hit information, while the separate `FullTrack` configuration records additional particle and step-level information.

The tracking output described on this page is therefore associated with the tracking-enabled configuration. Its availability should not be assumed for every simulation run.

## Tracking Output Files

The tracking-enabled configuration produces two important CSV files:

| File | Description |
|---|---|
| `_nt_Tracks.csv` | Contains information about particle tracks, including their initial and final properties. |
| `_nt_TrackSteps.csv` | Contains detailed information about individual Geant4 transport steps. |

These files provide complementary information: the track file describes the overall history of a particle track, while the track-step file records its step-by-step transport.

## Particle Track Information

The `_nt_Tracks.csv` file contains information about the particles transported by Geant4.

Its recorded columns include:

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

The columns provide several kinds of information:

**Event and GENIE association**

- `EventID`: Geant4 event identifier.
- `GenieEntry`: Entry associated with the GENIE input event.
- `GenieIndex`: Index of the corresponding particle in the GENIE event.
- `GenieStatus`: Status information from the GENIE record.
- `PrimaryTrackID`: Geant4 primary-track association.
- `GeniePDG`: PDG code recorded for the associated GENIE particle.

**Geant4 particle identification**

- `TrackID`: Unique Geant4 track identifier within an event.
- `ParentID`: Identifier of the parent track.
- `PDG`: PDG code of the Geant4 particle.
- `ParticleName`: Geant4 particle name.

**Particle creation and termination**

- `CreatorProcess`: Process responsible for creating the track, where applicable.
- `TrackStatus`: Final Geant4 track status.
- `EndProcess`: Process associated with the end of the recorded track.

**Particle kinematics and position**

- `GeniePx_GeV`, `GeniePy_GeV`, `GeniePz_GeV`, `GenieE_GeV`: GENIE four-momentum components.
- `StartX_mm`, `StartY_mm`, `StartZ_mm`: Initial particle position.
- `EndX_mm`, `EndY_mm`, `EndZ_mm`: Final particle position.
- `StartKE_MeV`: Initial kinetic energy.
- `EndKE_MeV`: Final kinetic energy.

Together, these fields allow the investigation of particle identities, kinematics, parent–daughter relationships, and track termination.

## Particle Transport Steps

The `_nt_TrackSteps.csv` file records individual Geant4 steps.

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

The most important step-level quantities include:

| Column | Description |
|---|---|
| `StepNumber` | Step number within the recorded track. |
| `PreX_mm`, `PreY_mm`, `PreZ_mm` | Position at the beginning of the step. |
| `PostX_mm`, `PostY_mm`, `PostZ_mm` | Position at the end of the step. |
| `PreKE_MeV` | Kinetic energy before the step. |
| `PostKE_MeV` | Kinetic energy after the step. |
| `Edep_MeV` | Energy deposited during the step. |
| `StepLength_mm` | Length of the step. |
| `Material` | Material associated with the step. |
| `Volume` | Geant4 volume associated with the step. |
| `ProcessDefinedStep` | Process defining the step. |

These records make it possible to reconstruct the recorded particle path and study how the particle's energy and position change during transport.

## Understanding Particle Relationships

The `TrackID` and `ParentID` fields are particularly useful for studying particle production.

A primary particle is represented by a track with no parent track in the Geant4 event. Secondary particles are associated with their parent through the `ParentID` field.

For example, consider the following simplified records:

| TrackID | ParentID | Particle |
|---:|---:|---|
| 1 | 0 | Primary particle |
| 2 | 1 | Secondary particle |
| 3 | 1 | Secondary particle |
| 4 | 2 | Further secondary particle |

This illustrates how a particle interaction can produce a genealogy of primary and secondary tracks.

The `CreatorProcess` field can help identify the process associated with the creation of a secondary particle. The `EndProcess` and `TrackStatus` fields provide information about how a track terminated or was stopped.

## Reading Tracking Data with Python

Pandas can be used to inspect the tracking CSV files.

```python
import pandas as pd

tracks = pd.read_csv("simulation_nt_Tracks.csv")
steps = pd.read_csv("simulation_nt_TrackSteps.csv")

print(tracks.head())
print(steps.head())
```

### Inspecting an Event

Select all tracks belonging to a particular event:

```python
event_id = 0

event_tracks = tracks[tracks["EventID"] == event_id]

print(event_tracks[
    ["TrackID", "ParentID", "PDG", "ParticleName",
     "CreatorProcess", "EndProcess"]
])
```

### Finding Secondary Particles

Select tracks that have a nonzero parent identifier:

```python
secondaries = tracks[tracks["ParentID"] != 0]

print(secondaries[
    ["EventID", "TrackID", "ParentID", "PDG",
     "ParticleName", "CreatorProcess"]
])
```

### Inspecting the Steps of a Track

Select the step records associated with a particular event and track:

```python
event_id = 0
track_id = 1

track_steps = steps[
    (steps["EventID"] == event_id) &
    (steps["TrackID"] == track_id)
].sort_values("StepNumber")

print(track_steps)
```

The resulting records can be used to examine the particle's recorded path through the detector.

## Studying Particle Creation and Termination

The tracking information can be used to investigate how particles are produced and how their transport histories end.

For example, inspect the distribution of creation processes:

```python
creation_counts = tracks["CreatorProcess"].value_counts(
    dropna=False
)

print(creation_counts)
```

Similarly, inspect the recorded track termination processes:

```python
end_process_counts = tracks["EndProcess"].value_counts(
    dropna=False
)

print(end_process_counts)
```

These summaries can help identify the processes contributing to particle production and track termination.

The interpretation of individual processes should be based on the recorded Geant4 process names and the associated track information.

## Applications

Detailed particle tracking can support several physics and detector studies:

- Investigating primary and secondary particle production.
- Following particle trajectories inside liquid argon.
- Studying energy loss and energy deposition along particle paths.
- Examining parent–daughter particle relationships.
- Investigating particle creation and termination processes.
- Comparing particle transport across different GENIE interaction channels.

## Important Notes

- Track and step information is available only when the corresponding recording functionality is enabled.
- `TrackID` and `ParentID` should be interpreted within their associated Geant4 event.
- GENIE particle information and Geant4 track information represent different stages of the simulation and should not be confused.
- A particle's recorded end point and end process describe its Geant4 track termination, not necessarily the complete physical history of the event.
- The recorded step data describe the transport information captured by the implementation; they should not automatically be interpreted as every possible internal Geant4 operation.

## Related Pages

- [Simulation Outputs](../simulation/outputs.md)
- [CSV Data Analysis](csv-data.md)
- [Visualization](visualization.md)
