# Simulation Workflow

This page describes the overall workflow of NuSimG4LAr, from neutrino interaction event generation to Geant4 particle transport and subsequent data analysis.

The workflow combines event generation, ROOT-based data handling, detector simulation, and scientific analysis.

## Workflow Overview

The simulation consists of several major stages:

```mermaid
flowchart TD
    A["GENIE Neutrino Interaction Generation"]
    B["GENIE ROOT Output"]
    C["gRooTracker Event Records"]
    D["NuSimG4LAr Input Processing"]
    E["Primary Particle Generation"]
    F["Geant4 Initialization"]
    G["Liquid Argon Detector Geometry"]
    H["Physics Processes and Particle Transport"]
    I["Event Simulation"]
    J["Simulation Output Files"]
    K["ROOT / Python Data Analysis"]
    L["Plots, Histograms, and Scientific Results"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    F --> H
    G --> I
    H --> I
    I --> J
    J --> K
    K --> L
```

## Stage 1 — Neutrino Interaction Generation

Neutrino interaction events are generated using [GENIE](https://genie-mc.org/).

GENIE models neutrino interactions with the target nucleus and produces event records describing the interaction and its final-state particles.

The generated events can include different interaction channels, depending on the selected GENIE configuration.

In the NuSimG4LAr workflow, the event samples are organized into ROOT files for subsequent simulation.

## Stage 2 — ROOT Event Data

The GENIE event records are stored in ROOT files using the gRooTracker format.

The input files contain a `gRooTracker` tree with event information and particle records.

Relevant particle information includes:

- PDG particle identifiers
- Particle status codes
- Four-momentum components
- Particle positions and vertices
- Event-level interaction information

The simulation application reads these records to prepare the particles for Geant4 transport.

See [GENIE Input Data](../simulation/input-data.md) for further details.

## Stage 3 — Primary Particle Generation

The primary particle generator reads the selected event information from the GENIE input file.

The event record is used to identify particles and obtain their initial kinematic information.

The selected particles are then introduced into the Geant4 simulation as primary particles.

The exact selection criteria, treatment of particle status codes, and initial vertex handling depend on the implementation of the primary generator.

## Stage 4 — Geant4 Initialization

Before particle transport begins, Geant4 initializes the simulation environment.

This includes:

- Detector geometry
- Materials
- Physics configuration
- Particle definitions
- Simulation actions
- Event processing

The detector environment is based on liquid argon.

The geometry and physics configuration determine how particles propagate and interact within the simulation.

## Stage 5 — Particle Transport

Geant4 simulates the propagation of the generated particles through the detector environment.

During transport, particles may undergo physical interactions, lose energy, produce secondary particles, or terminate their tracks.

The resulting particle behavior depends on the selected physics configuration, particle properties, and detector geometry.

## Stage 6 — Simulation Output

The simulation records selected information from the generated events and the Geant4 transport process.

Depending on the application version and output configuration, recorded information may include:

- Event identifiers
- Particle types and PDG identifiers
- Energy deposition
- Particle positions
- Track and parent relationships
- Step-level transport information

The output files provide the data needed for subsequent scientific analysis.

See [Simulation Outputs](../simulation/outputs.md).

## Stage 7 — Data Analysis

The generated simulation outputs can be processed using ROOT, Python, or other scientific analysis tools.

Typical analysis tasks include:

- Event-level summaries
- Particle multiplicity studies
- Energy deposition distributions
- Particle identification
- Track and genealogy studies
- Histogram generation
- Spatial visualization of particle transport

The analysis stage converts the raw simulation output into information suitable for scientific interpretation.

## Workflow Reproducibility

For reproducible simulations, the following information should be recorded:

- GENIE input sample and configuration
- Input ROOT file names
- NuSimG4LAr application version
- Geant4 version
- ROOT version
- Physics configuration
- Detector geometry configuration
- Number of simulated events
- Execution environment
- Output directory and analysis procedure

These details help ensure that simulation results can be interpreted and reproduced.

## Related Documentation

- [Project Overview](overview.md)
- [Software Requirements](../getting-started/requirements.md)
- [GENIE Input Data](../simulation/input-data.md)
- [Running Simulations](../simulation/single-run.md)
- [Simulation Outputs](../simulation/outputs.md)
- [Data Analysis](../analysis/csv-data.md)
