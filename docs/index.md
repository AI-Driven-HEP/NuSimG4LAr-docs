# NuSimG4LAr Documentation

**Neutrino Simulation with Geant4 in Liquid Argon**

Welcome to the documentation of **NuSimG4LAr**, a scientific simulation project that connects GENIE neutrino interaction event data with the Geant4 simulation toolkit to study particle propagation and energy deposition in a liquid argon detector environment.

The project provides a framework for processing GENIE-generated neutrino interaction events, simulating the resulting particles in Geant4, and recording simulation outputs for further analysis.

---

## Overview

NuSimG4LAr brings together three major scientific software tools:

| Software | Role |
|---|---|
| [GENIE](https://genie-mc.org/) | Neutrino interaction event generation |
| [Geant4](https://geant4.web.cern.ch/) | Particle transport and detector simulation |
| [ROOT](https://root.cern/) | Event data storage, input processing, and scientific analysis |

The simulation uses GENIE ROOT files containing event records in the gRooTracker format as input to Geant4.

The generated particles are transported through a liquid argon detector environment, where their interactions and energy deposition can be studied.

## Simulation Workflow

The general workflow consists of the following stages:

1. **GENIE event generation** — Prepare neutrino interaction events and store them in ROOT files.
2. **Input processing** — Read the GENIE gRooTracker event records and identify the particles to be transported.
3. **Geant4 simulation** — Initialize the detector geometry and physics configuration, then simulate particle transport.
4. **Data recording** — Collect relevant event information and simulation results.
5. **Output analysis** — Process the resulting data to investigate particle behavior, energy deposition, and event characteristics.

## Documentation

<div class="grid cards" markdown>

- :material-book-open-variant:{ .lg .middle } **Introduction**

    ---

    Learn about the project, its objectives, and the overall simulation workflow.

    [:octicons-arrow-right-24: Project Overview](introduction/overview.md)

- :material-rocket-launch:{ .lg .middle } **Getting Started**

    ---

    Set up the software environment, build the application, and prepare for your first simulation.

    [:octicons-arrow-right-24: Getting Started](getting-started/requirements.md)

- :material-play-circle:{ .lg .middle } **Running Simulations**

    ---

    Understand the GENIE input files, execute individual or batch simulations, and inspect the outputs.

    [:octicons-arrow-right-24: Simulation Guide](simulation/input-data.md)

- :material-chart-box:{ .lg .middle } **Data Analysis**

    ---

    Explore the output data, particle tracking information, and analysis workflow.

    [:octicons-arrow-right-24: Analysis Guide](analysis/csv-data.md)

- :material-wrench:{ .lg .middle } **Reference**

    ---

    Find technical details, command references, troubleshooting guidance, and source-file descriptions.

    [:octicons-arrow-right-24: Reference Guide](reference/commands.md)

</div>

## Project Scope

The documentation describes the simulation workflow, software configuration, execution procedures, output data, and analysis methods.

It is intended to help users understand and reproduce the simulation without requiring them to study the application source code as a prerequisite.

!!! note "Documentation status"

    This documentation is being developed progressively. Configuration details, execution instructions, and output descriptions will be refined to reflect the verified behavior of the simulation software.

## Project Repository

[**NuSimG4LAr Documentation Repository**](https://github.com/AI-Driven-HEP/NuSimG4LAr-docs)

