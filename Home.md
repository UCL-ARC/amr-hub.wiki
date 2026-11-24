# AMR-Hub

**An open-source agent-based model for exploring hospital workflows, human movement, and antimicrobial resistance (AMR) transmission.**

AMR-Hub combines hospital layouts, agent schedules, movement, tasks, and infection dynamics in a simulation framework. It is designed for research workflows where sensitive healthcare data remains inside a Trusted Research Environment (TRE), separate from the open-source simulation software.

## Where should I start?

- **I want to understand the project:** Read the [project overview](https://github.com/UCL-ARC/amr-hub#amr-hub-project).
- **I want to run or configure a simulation:** Start with the [technical documentation](https://amr-hub.readthedocs.io/) and [examples](https://github.com/UCL-ARC/amr-hub/tree/main/examples).
- **I want to prepare a hospital floorplan:** See the [[Floorplan|Floorplan]] and the [full extraction documentation](https://github.com/UCL-ARC/amr-hub/blob/main/python-code/docs/floorplan_extraction.md).
- **I want to understand the planned infection model:** See the [[Infection Model|Infection Model]].
- **I want to explore the literature:** See the [[References|References]], with general and task-mobility references.
- **I want to contribute:** Read the [contributing guidelines](https://github.com/UCL-ARC/amr-hub/blob/main/CONTRIBUTING.md).

## How it fits together

1. **Prepare inputs** such as simulation configuration, hospital geometry, and agent location or schedule data.
2. **Run the simulation** to model agent movement, tasks, occupancy, and infection dynamics.
3. **Analyse outputs** such as movement trajectories, task histories, interactions, and infection progression.

See the [workflow overview](https://github.com/UCL-ARC/amr-hub#overall-workflow) for more detail.

> **Data and privacy:** Do not add real patient or hospital data, secrets, or large files to this repository. Use only synthetic fixtures in tests; keep sensitive data within the appropriate TRE.