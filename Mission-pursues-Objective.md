# Intent

Illustrates how a set of Missions may be planned to achieve a set of Objectives.

# Motivation

[A scenario consisting of a problem and a context in which this pattern can be used.]

An Objective represents a specific interest that one or more stakeholders have in the successful execution of a mission. A Project is a kind of Authority that supplies a related set of Missions in pursuit of a set of Objectives. Stakeholders represent Objectives.

Example. We have a Project: the Surrogate Pilot Project. Our NAVAIR sponsor has new concepts for a new operational paradigm between Government and Industry called the Systems Engineering Transformation (SET) Framework. It defines four elements that notionally relate to phases of the of the Department of Defense (DoD) acquisition cycle. These elements have traditionally been done using document-centric approaches. The objectives seek to formally characterize these elements using models. 

Noting that Objectives differ from Requirements in that they are not the result of negotiated agreement between customer and supplier, they need not be mutually consistent, and a Mission pursues but need not completely achieve all its Objectives. In a sense, the set of Requirements for a Mission represents the minimum acceptable achievement of Objectives for a given cost, schedule, and risk.

Our plan is to provide examples using a hypothetical mission and systems that allows us to trace these objectives to examples with more emphasis on the information and artifacts collected as models and associated model relationships, rather than traditional processes.

# Applicability

[Situations in which this pattern is usable; the context for the pattern.]

I think the way we have formalized the Surrogate Pilot Project makes this applicable, but also makes this a good test. The biggest question we still have is how best to trace our evidence to one or more objectives.

# Structure

This is notionally the top-level view of our Project, Missions, Stakeholders and Objectives.

![Example](https://github.com/st4se/playground/blob/master/Mission_pursues_Objective.jpg)

# Participants

[A listing of the classes and data properties used in the pattern and their roles in it.]

<mission:Mission> <mission:pursues> <mission:Objective>

# Collaboration

[A description of object properties in the pattern and what they mean.]

Mission <mission:pursues> Objective

Objective <base:aggregates> Objective

# Consequences

[A description of the results, side effects, and trade offs caused by using the pattern.]
Implementation

[A description of TBox and ABox implementations of the pattern in OWL 2 Functional Syntax.]

# Known Uses

[Examples of real usages of the pattern.]

# Related Patterns

* Objective aggregates Objective

* Stakeholder represents Objective

* Stakeholder represents Concern

* Project supplies Mission

Illustrates the relation between Stakeholders and their Concerns. (A mission:Objective is a specialization of project:Concern.)
