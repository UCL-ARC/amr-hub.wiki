# AMR-Hub: proposed contribution and novelty

> **Draft for discussion.** This page describes a proposed research
> contribution, not an established priority or a claim that all components
> have been implemented or validated.

## Proposed contribution

AMR-Hub aims to provide an open-source, adaptable hospital agent-based
modelling framework that connects **floorplan geometry**, **task-driven
mobility**, and **infection models** in a workflow designed for Trusted
Research Environments (TREs). Its proposed contribution is a way to study
how hospital layout and partially observed activity influence simulated
contact opportunities, and ultimately how those opportunities may
contribute to the spread of infections involving antimicrobial-resistant
pathogens. The intended infection model will address multiple infections
caused by multiple pathogen strains.

The research question concerns how these elements work together. The
potential contribution is to make the relationships and assumptions between
them explicit, use the framework across different layouts and data scenarios,
and evaluate how uncertainty in
unrecorded activity affects the resulting contact and infection-model
outcomes. Whether this provides a distinct, useful improvement must be
demonstrated through comparison and validation.

## How the components connect

1. **[Floorplans](https://github.com/UCL-ARC/amr-hub/wiki/Floorplan)**
   describe the spatial setting: rooms, walls, doors and connections. The
   existing extractor converts configured, labelled DXF geometry to the
   simulation's YAML format. Floorplan accuracy and connectivity affect
   where agents can travel and meet.
2. **[Task mobility](https://github.com/UCL-ARC/amr-hub/wiki/Task-Mobility)**
   connects recorded activities and the spatial setting to agent movement.
   The agreed direction for filling gaps is a needs-based approach inspired
   by Brandon and Price, starting with hunger, fatigue and toilet urge.
   Its scheduler remains to be developed and evaluated.
3. **[Infection models](https://github.com/UCL-ARC/amr-hub/wiki/Infection-Model)**
   are intended to use relevant simulated interactions and other specified
   mechanisms to study infections caused by multiple pathogen strains. The
   pathogens, resistance characteristics and transmission mechanisms remain
   to be defined; a validated multi-strain model is not yet established.

In the intended workflow, floorplan geometry constrains movement;
recorded and simulated tasks help determine where agents spend time; and
the resulting contact opportunities inform an infection model appropriate to
the pathogen and transmission route being studied. Proximity is not itself
proof of contact, exposure or transmission, and different infection
mechanisms may require information beyond proximity.

## What is potentially distinctive

- **A connected, adaptable workflow:** bring geometry preparation, activity
  and infection mechanisms together so that their assumptions can be
  inspected and varied rather than hidden in a single scenario.
- **Uncertainty in missing activity:** use the agreed needs-based direction
  to explore alternative plausible histories between records, rather than
  treating one inferred trajectory as observed fact.
- **AMR-oriented infection modelling:** work towards representing multiple
  infections and pathogen strains with different resistance characteristics,
  subject to a defined and evaluated infection model.
- **TRE-oriented research software:** keep sensitive healthcare data within
  the appropriate TRE while developing and sharing the open-source framework
  and suitably governed outputs.

These are **proposed strengths**, not claims that AMR-Hub is the first
project to offer them or that their benefits are already proven. In
particular, applying a needs-based model to hospital workers requires
hospital-specific assumptions and evaluation; the general-population
evidence informing it does not validate hospital behaviour.

## Relationship to previous work

The literature review in [PR #231](https://github.com/UCL-ARC/amr-hub/pull/231)
identifies relevant precedents:

- **Curtis et al. (2013)** used electronic medical-record events to construct
  healthcare-worker contact networks. Routine-record-based contact
  reconstruction is therefore not new.
  [DOI](https://doi.org/10.1371/journal.pone.0079906)
- **Brandon and Price (2019)** modelled human activities using changing
  needs, informing the chosen approach to task mobility. Their study is not
  validation of healthcare-worker behaviour.
  [DOI](https://doi.org/10.1038/s41370-019-0156-z)
- **Scaria et al. (2023)** developed and evaluated a hospital-specific
  agent-based infection model using primary hospital data. It is an
  important precedent for hospital-specific modelling and evaluation.
  [DOI](https://doi.org/10.1371/journal.pone.0284611)
- **Thota et al. (2025)** combined staff/device movement data, a digitised
  hospital floorplan and exposure modelling. Combining geometry, movement
  and infection-related outcomes is therefore not by itself a novelty claim.
  [DOI](https://doi.org/10.1145/3765612.3767222)
- **Caudill and Lawson (2017)** modelled antibiotic resistance and infection
  spread in a hospital ward. AMR-related mechanisms also have prior art.
  [DOI](https://doi.org/10.1016/j.jtbi.2017.03.025)

See the full [References](https://github.com/UCL-ARC/amr-hub/wiki/References)
page for further literature and the
[software comparison](https://github.com/UCL-ARC/amr-hub/blob/a0be089016e8f527388234f808ddd0139b0aec48/docs/novelty-review/closest-software-comparators.md)
for additional comparators.

## Evidence needed

To establish the contribution, the project will need to demonstrate:

1. **Reusable integration:** documented interfaces and reproducible
   examples showing how floorplan, activity and infection components are
   configured and connected.
2. **Geometry and activity quality:** checks of floorplan geometry and
   connectivity, comparison of needs-based mobility with simpler baselines,
   and independent mobility or contact observations where available.
3. **Infection-model specification and evaluation:** explicit strain,
   resistance and transmission assumptions, followed by validation
   appropriate to the pathogens and outcomes studied.
4. **Uncertainty and usefulness:** sensitivity to missing records, activity
   assumptions, geometry and infection parameters, and whether these change
   contact estimates or intervention conclusions.

Until that evidence is available, simulated histories should be presented
as model-dependent scenarios, not verified reconstructions of individual
behaviour or validated predictions of AMR transmission.
