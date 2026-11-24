# Task mobility

> **Draft.** The team has agreed to use needs-based tasks for task mobility.
> The scheduler design and its implementation details remain to be developed
> and validated.

## Motivation

Routine hospital records can anchor some activities to times and locations,
but they do not capture every journey or task. For example, a worker may
follow someone through a door without a separate access event, or take a
break that is not recorded. A gap in the records does not tell us whether
the person stayed in place, moved elsewhere, or performed another task.

## Decision: needs-based tasks

To represent activities and movement in these gaps, AMR-Hub will use a
**needs-based model**, following the general approach of
[Brandon and Price (2019)](https://doi.org/10.1038/s41370-019-0156-z).
Their model uses changing needs, thresholds and urgency to select activities.
We will adapt this approach to hospital workers, known tasks and the available
floorplan rather than assume that parameters from a general-population study
apply directly to healthcare.

We will start with three needs:

- **Hunger:** may lead to a meal or food break.
- **Fatigue:** may lead to rest.
- **Toilet urge:** may lead to a toilet visit.

Needs represent modelled internal pressures, not measurements of a
particular person's physiological state. They can increase over time and
motivate a task that reduces the relevant need. The rules, initial levels,
rates, thresholds, durations and destinations must be documented and
parameterised or tested as assumptions.

## Alternatives considered

The task-mobility review considered these alternatives:

| Approach | What it offers | Why it is not the initial choice |
| --- | --- | --- |
| Direct travel or waiting between recorded tasks | A transparent baseline with few additional assumptions. | It does not represent unrecorded breaks or other activities that can affect where workers meet. |
| Fixed schedules or activity diaries | Interpretable activities and timings, potentially informed by diaries. | Fixed timings can fit poorly around interrupted or irregular care work; suitable diary data may not be available. |
| Stochastic activity and dwell-time models | Sample transitions and durations for work, breaks and travel. | Useful for irregular timing, but require suitable data and constraints to avoid implausible activities or conflicts with commitments. |
| Utility-based scheduling | Explicitly trades off urgency, timing, travel, preference and disruption. | Utility weights may be arbitrary or difficult to identify without data; hard constraints still have to be enforced. [Ordóñez (2017)](https://doi.org/10.3929/ethz-b-000206133) provides a mobility example, although the review assessed only its public abstract. |
| Full belief–desire–intention (BDI) planning | Represents beliefs, persistent intentions, plans and their reconsideration. | Adds state, assumptions and validation burden before there is evidence that this complexity is needed for the current question. See the [GAMA BDI tutorial](https://gama-platform.org/wiki/1.9.1/BDIAgents_step2) for the architecture. |
| Direct contact-network generation | Generates contacts efficiently from observed or estimated contact statistics. | Does not generate geometric routes or detailed room-use scenarios, which are important to task mobility. [Duval et al. (2024)](https://doi.org/10.1371/journal.pcbi.1012227) is a relevant network comparator. |
| Joint/social activity models | Can explicitly coordinate shared activities between agents. | Require evidence and rules for partner choice, availability and duration; co-location alone is not evidence of a conversation. |

Needs-based tasks are the **best fit for the current stage** because they
give a clear reason for generating unrecorded activities, can respond to
changing needs and available time, and build on the internal-state variables
already present in AMR-Hub. They provide a simpler starting point than full
BDI while allowing feasible tasks to be selected around recorded
commitments. This is a practical design decision, not a demonstrated
superiority over the alternatives: parameters remain uncertain and the
approaches should be compared against data where possible.

## Proposed scheduling approach

A first scheduler could:

1. Update each agent's needs and identify available time around recorded or
   otherwise mandatory commitments.
2. Generate candidate activities appropriate to the agent, time, accessible
   destinations and available resources. Include the option of no additional
   activity.
3. Filter candidates against hard constraints, including commitments,
   accessible routes, travel time, activity duration, capacity and staffing
   requirements.
4. Choose among feasible candidates using a simple, documented needs-based
   rule. Record the source of each generated activity and its parameters.
5. Execute the task and reduce the relevant need when it completes according
   to the chosen relief rule. Define what happens when tasks are interrupted,
   cannot start, or are abandoned.

An illustrative feasibility check for an activity at location `C`, between
an available location `A` and the next commitment at `B`, is:

```text
travel(A, C) + activity duration + travel(C, B) + buffer
    <= available time between commitments
```

The available time must follow the actual meaning and uncertainty of the
source timestamps. If even direct travel between anchors is infeasible, the
model should report the conflict rather than silently discard a commitment.
Policies for uncertainty, interruptions, staffing cover and break protections
need agreement with clinical and operational partners.

Co-location is not automatically a conversation: a joint social task would
need explicit rules for both agents' availability and participation.

## How this relates to the current model

The existing model provides building blocks: agent internal state includes
hunger and toilet need, with fatigue for healthcare workers, and configurable
updates; the task system represents activities, timing, locations and
progress. Internal need levels do not currently constitute a complete
needs-driven task scheduler. In particular, task generation, scheduling
constraints and need relief on task completion remain proposed work.

## Uncertainty and evaluation

- **Separate observed and simulated events.** Record the source, assumptions
  and parameters for generated activities. Simulated needs and visits are
  possible histories, not proof of what an individual did.
- **Distinguish use cases.** Retrospective reconstruction may hold reliable
  observations fixed or allow documented tolerances. Counterfactuals may
  change future activities, so specify which events remain fixed and why.
- **Compare baselines.** Compare needs-based tasks with direct travel or
  waiting and, where useful, a scheduled or stochastic-break model. Hold
  geometry, contact definitions and other assumptions consistent.
- **Verify and validate separately.** Use synthetic schedules to test
  feasibility, conflicts, resource constraints, interruption and
  reproducibility. Where governance permits, compare against independent
  observations such as time-and-motion or location data. Held-out recorded
  events test prediction of recorded events, not unobserved breaks.
- **Report sensitivity.** Vary needs parameters, activity choices,
  destinations and missing-data assumptions; report distributions and their
  dependence on those assumptions, not just one trajectory.

Simulated proximity is a contact opportunity, not proof of physical touch,
infection or transmission. Without suitable independent observations, the
model supports scenario exploration rather than validated recovery of
individual behaviour.

## References

1. **Brandon and Price (2019).** *Calibrating an agent-based model of
   longitudinal human activity patterns using the Consolidated Human
   Activity Database*. The needs-based model informing our approach.
   [DOI](https://doi.org/10.1038/s41370-019-0156-z)
2. **Ordóñez (2017).** *Scheduling weekly flexible activities in a
   large-scale multi-agent mobility simulator*. Utility-based scheduling.
   [Record and DOI](https://doi.org/10.3929/ethz-b-000206133)
3. **GAMA Platform.** *BDI agents tutorial*, version 1.9.1. Framework
   documentation, not healthcare validation.
   [Documentation](https://gama-platform.org/wiki/1.9.1/BDIAgents_step2)
4. **Duval et al. (2024).** *An algorithm to build synthetic temporal contact
   networks based on close-proximity interactions data*. Contact-network
   comparator. [DOI](https://doi.org/10.1371/journal.pcbi.1012227)
5. **Stone et al. (2026).** *Generating a Contact Matrix for Aged Care
   Settings in Australia: An Agent-Based Model Study*. Task-driven activities
   and contacts in aged care. [DOI](https://doi.org/10.18564/jasss.5993)

See the full [References](https://github.com/UCL-ARC/amr-hub/wiki/References)
page for the wider literature.
