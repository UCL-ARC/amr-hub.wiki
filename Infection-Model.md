# Infection model

AMR-Hub will model multiple infections caused by multiple strains of pathogens, reflecting the project's focus on antimicrobial resistance
(AMR). This will allow the model to represent infections involving strains with different resistance characteristics. It will further enable simultaneous infections of different pathogens, with consequences for hosts.

Structurally, the infection model relies on a new agent - the `Infection` agent - and an interface - the `Hostable` interface. 

<img width="1014" height="328" alt="infectionFramework" src="https://github.com/user-attachments/assets/e6b891fc-678c-46b4-8e4f-4394f4ff279e" />

## `Infection`

represents an active infection, ie a population of pathogens (bacteria, viruses) which are capable of reproducing. Based on the specific pathogen involved, its strain, and the application of drugs or cleansing agents to its host, that population may grow or shrink. If the population is small enough, the infection dies out.

The pathogen load of an infection determines the extent of symptoms its host may display. This has intentionally been left extensible to enable further work on the presentation of symptoms, the impact of host comorbidities, and relevant epidemiological phenomena.

## `Hostable`

an interface which allows people and objects to host active infections - that is, collections of `Infection` agents. 

Medications or cleansing can be applied to the `Hostable` agent, depending on the nature of the agent. For example:
* a patient might both receive drugs and also have their IV line cleaned; 
* a staff member will clean their hands or use PPE, but typically not be taking antibiotics; 
* a workstation may host an active colony of bacteria which can transfer between staff members who use it. It can be cleaned but obviously cannot take medication.

## Interactions

`Infection` instances can trigger the creation of new `Infection` agents when agents which implement `Hostable` come into contact with one another. Larger pathogen loads make transition more likely, although this process can also be mediated by the infectivity and virulence of the specific pathogen strain.
 
Because `Hostable` is an interface, specific subtypes of agents have more control over the ways in which they represent the progression and transfer of infections. Human agents may distinguish between the more traditional phases of carriage, colonisation, and infection by the pathogen load, and may moderate their behaviours accordingly. A door may be host to a pathogen load which shrinks over time, whereas a wet sink might allow the same pathogens to survive for longer.



# Next steps

In the timeframe available to us, a simple implementation of these is a necessary first step. This prototype can be expanded upon in future work in conjunction with epidemiologists based on specific interests and needs.

## Phase 1: Implementing `Hostable`

**Goal:** implementing the `Hostable` interface in terms of transferring objects among themselves.
**Success condition:** Unit tests showing the spread of a dummy infection through the entire simulated space. Confirm ability of disease to transfer between a fully connected component of: staff, patients, doors, workstations, and sinks. Recreate contact trace of the spread. Confirm that, if different `Infection_Stub` are initialised in different locations, the contact trace reflects those different start points.

Stub the `Infection` agent, treating it as an object which is transferred between `Hostable`s without consideration for infectivity or host differences. Each `Infection_Stub` should be distinguished by the enum defining its type (initially: e coli, pneumonia, or staph); strains will be implemented at a later stage.

## Phase 2: Refining `Hostable` - updating behaviours

**Goal:** refining different agent classes in their handling of the stubbed `Infection` agent.
**Success condition:** agents with infections behave differently - eg the number of rest, nutrition, or toilet breaks increase. 

## Phase 3: Refining the `Infection` agents - different transfer mechanisms

**Success condition:** The contact traces should be different for e coli, pneumonia, and staph, as their mechanisms for spread are distinct.

## Phase ???: TBC

# Bibliography

Silvestri, L., van Saene, H.K.F., van Saene, J.J.M. (2011). Carriage, Colonization and Infection. In: van Saene, H., Silvestri, L., de la Cal, M., Gullo, A. (eds) Infection Control in the Intensive Care Unit. Springer, Milano. https://doi.org/10.1007/978-88-470-1601-9_2

