# Source Code Organization

This page describes the organization and responsibilities of the main source files in NuSimG4LAr.

The purpose is to help users understand how the simulation is structured and where its main operations are implemented, without reproducing the source code.

## Overview

NuSimG4LAr is a C++ application built on the Geant4 simulation framework.

Its source code is organized into several components responsible for:

- Application initialization
- Detector geometry construction
- Particle generation from GENIE input data
- Geant4 action initialization
- Event and run management
- Particle transport and energy-deposition recording

The exact file organization may vary between project versions and configurations.

## Main Source Files

The principal source files include:

| File | Main responsibility |
|---|---|
| `main.cc` | Application entry point and simulation initialization. |
| `ActionInitialization.hh/.cc` | Registers and initializes the Geant4 user actions. |
| `DetectorConstruction.hh/.cc` | Defines the detector geometry and materials. |
| `PrimaryGeneratorAction.hh/.cc` | Reads GENIE event information and generates primary particles. |
| `RunAction.hh/.cc` | Handles run-level initialization and termination. |
| `EventAction.hh/.cc` | Handles event-level operations and event information. |
| `SteppingAction.hh/.cc` | Handles operations associated with individual Geant4 transport steps. |

The header files (`.hh`) generally contain class declarations, while the implementation files (`.cc`) contain the corresponding definitions.

Some project versions may use `.h` and `.cpp` extensions instead.

## Application Entry Point

### `main.cc`

This file contains the main entry point of the application.

Its responsibilities include:

- Reading the input GENIE ROOT filename from the command line.
- Initializing the Geant4 simulation environment.
- Configuring the physics list and detector construction.
- Creating the appropriate run manager.
- Starting the event-processing loop.

The executable accepts the input ROOT file as an argument.

For details on running the application, see [Running a Single Simulation](../simulation/single-run.md).

## Detector Geometry

### `DetectorConstruction.hh/.cc`

These files define the detector geometry and the materials used in the simulation.

The detector construction is responsible for:

- Defining the world volume.
- Creating the liquid argon geometry.
- Defining the relevant materials.
- Placing the detector volumes within the geometry.

The detector geometry determines the environment through which particles are transported by Geant4.

## Primary Particle Generation

### `PrimaryGeneratorAction.hh/.cc`

These files handle the generation of primary particles from GENIE event information.

The implementation reads the relevant information from the gRooTracker ROOT input and uses it to initialize the primary particles for Geant4.

The input information includes particle identifiers, status codes, four-momentum components, and vertex coordinates.

This component provides the connection between GENIE-generated interaction events and the Geant4 simulation.

For further information, see [GENIE Input Data](../simulation/input-data.md).

## Action Initialization

### `ActionInitialization.hh/.cc`

These files register the Geant4 user actions required by the simulation.

Depending on the project configuration, these actions may include:

- Primary particle generation
- Run-level operations
- Event-level operations
- Step-level operations

This component connects the individual action classes to the Geant4 run manager.

## Run Management

### `RunAction.hh/.cc`

These files handle operations associated with the beginning and end of a simulation run.

Typical responsibilities include run initialization, preparation of run-level information, and finalization of run-related operations.

Run-level output and reporting may also be handled here, depending on the implementation.

## Event Management

### `EventAction.hh/.cc`

These files handle operations associated with individual Geant4 events.

They provide an appropriate location for event-level initialization, event completion handling, and event-related information management.

Event-level information can be used to organize and associate recorded simulation data.

## Particle Transport and Stepping

### `SteppingAction.hh/.cc`

These files handle operations associated with individual Geant4 transport steps.

Depending on the simulation configuration, the stepping action may be responsible for recording information such as:

- Particle positions before and after a step
- Particle kinetic energy
- Energy deposited during the step
- Step length
- Material and volume information
- Process associated with the step

The detailed tracking functionality depends on the selected project version and its recording configuration.

See [Particle Tracking and Transport Analysis](../analysis/tracking.md) for further information.

## Additional Analysis Tools

### `inspect_genie.C`

This ROOT macro was used as an auxiliary tool during the development and inspection of GENIE input samples.

It is separate from the main Geant4 executable and should not be confused with the simulation's runtime components.

Additional Python scripts may also be used to analyze and visualize the generated CSV files.

## Build Configuration

### `CMakeLists.txt`

The CMake configuration describes how the project is built.

It specifies the source files, dependencies, and build settings required to compile the simulation executable.

The project uses CMake to locate and configure the required Geant4 and ROOT components.

For build instructions, see [Building the Project](../getting-started/building.md).

## Different Project Configurations

NuSimG4LAr has been developed in different configurations, including:

- `numu_WithoutTrack`: A configuration focused on simulation and detector hit output.
- `numu_2000evnt_FullTrack`: A separate configuration developed to record additional particle and step-level tracking information.

Some source files and recording features may therefore differ between these configurations.

When studying or modifying the project, always check the source code belonging to the version being used.

## Important Notes

- This page describes the logical responsibilities of the principal source files rather than documenting their complete implementation.
- Actual class names, file extensions, and responsibilities may change between project versions.
- The source code is maintained separately from this documentation repository.
- Users who need to modify the simulation should consult the corresponding source-code repository and its build configuration.

## Related Pages

- [Project Overview](../introduction/overview.md)
- [Simulation Workflow](../introduction/workflow.md)
- [Building the Project](../getting-started/building.md)
- [Command Reference](commands.md)
- [Troubleshooting](troubleshooting.md)
