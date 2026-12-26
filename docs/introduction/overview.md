# Project Overview

NuSimG4LAr is a scientific simulation project designed to connect neutrino interaction event data generated with GENIE to particle transport and detector simulation using Geant4 in a liquid argon environment.

The project provides a framework for studying the propagation of particles produced in neutrino interactions, their interactions with detector materials, and the resulting simulation observables.

## Scientific Motivation

Neutrino interactions in argon can produce a variety of final-state particles, including charged leptons, nucleons, mesons, and nuclear fragments.

Understanding how these particles propagate through liquid argon and deposit energy is important for interpreting detector response and developing simulation-based studies for liquid argon neutrino experiments.

NuSimG4LAr combines neutrino interaction event generation with particle transport simulation to provide a workflow for studying these processes.

## Software Components

### GENIE

[GENIE](https://genie-mc.org/) is used to generate neutrino interaction events.

The generated events contain information about the interaction, the target nucleus, and the particles produced in the event.

NuSimG4LAr uses GENIE ROOT output in the gRooTracker format as simulation input.

### Geant4

[Geant4](https://geant4.web.cern.ch/) provides the particle transport and interaction simulation.

It handles the propagation of particles through the detector geometry and models their interactions with the detector material according to the selected physics configuration.

### ROOT

[ROOT](https://root.cern/) is used for event data storage and processing.

In the NuSimG4LAr workflow, ROOT files provide the GENIE event records used as input to the simulation. ROOT-based tools can also be used for subsequent analysis of simulation results.

## Simulation Concept

The simulation workflow can be divided into the following conceptual stages:

1. Generate neutrino interaction events using GENIE.
2. Store the generated event records in ROOT files.
3. Read the event information and identify the particles to be transported.
4. Initialize the Geant4 detector geometry and physics configuration.
5. Simulate particle propagation and interactions in liquid argon.
6. Record the selected simulation observables.
7. Analyze the simulation output using ROOT, Python, or other scientific analysis tools.

## GENIE Event Input

The simulation uses ROOT files containing a `gRooTracker` event tree.

The event records provide information such as:

- Particle PDG identifiers
- Particle status codes
- Particle four-momenta
- Particle positions and vertices
- Event-level interaction information

The exact interpretation of these fields and their use in primary particle generation are described in the [Input Data](../simulation/input-data.md) section.

## Detector Environment

The Geant4 simulation uses a liquid argon detector environment.

The detector geometry, world dimensions, physics list, particle generation settings, and output configuration are defined by the simulation application.

These implementation details are documented separately and should be interpreted according to the version of the simulation being used.

## Simulation Outputs

The simulation records selected information about the generated events and the particles transported through the detector.

Depending on the application configuration, output information may include:

- Event identifiers
- Particle identifiers and particle types
- Energy deposition
- Particle positions
- Track and parent relationships
- Step-level transport information

The available output files and their data structures are described in the [Output Verification](../simulation/outputs.md) and [Data Analysis](../analysis/csv-data.md) sections.

## Project Scope

NuSimG4LAr focuses on the integration of GENIE event records with Geant4 particle transport in a liquid argon environment.

The documentation covers:

- Software installation and environment configuration
- Application compilation
- GENIE input preparation
- Simulation execution
- Batch processing
- Output verification
- Particle tracking and data analysis
- Troubleshooting and reproducibility

The project documentation does not replace the official GENIE, Geant4, or ROOT manuals. Instead, it explains how these tools are used together within the NuSimG4LAr simulation workflow.

## Related Documentation

- [Simulation Workflow](workflow.md)
- [Software Requirements](../getting-started/requirements.md)
- [GENIE Input Data](../simulation/input-data.md)
- [Running Simulations](../simulation/single-run.md)
