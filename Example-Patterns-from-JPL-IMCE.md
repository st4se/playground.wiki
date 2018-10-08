# Mission Ontology Patterns
## Objective aggregates Objective
Illustrates how a set of Objectives to be achieved may relate to each other.
## Mission pursues Objective
Illustrates how a set of Missions may be planned to achieve a set of Objectives.
## Mission deploys Component
Illustrates how a Mission deploys a set of top-level Components (sometimes called _Systems_) corresponding to its top-level design and implementation choices. 
## Component contains Component
Illustrates how a Component may be composed of other components. The meaning of _contains_ is context-dependent, but it is always an inverse-functional property. Within a given context, a Component may be contained in at most one Component.
## Component aggregates Component
Illustrates how a Component may be an aggregation of other components. The meaning of _aggregates_ is context-dependent, but it is not an inverse-functional property. Within a given context, a Component may be aggregated in more than one Component.
## Component presents Interface
Illustrates how the externally-visible properties of a Component are organized and described.
## Junction joins Interface
Illustrates how Interfaces may be joined to connect Components.
## {Component, Mission} performs Function
Relates Components and Missions to their intended Functions.
## Function invokes Function
Illustrates how Functions are decomposed.
## {Item, Flow} traverses Junction
Illustrates the movement of discrete (Item) and non-discrete (Flow) matter or energy across Junctions.
## Interface {transfersIn, transfersOut} {Item, Flow}
Illustrates the movement of Items and Flow across Interfaces.
## Requirement Specification
### Requirement specifies (Constraint constrains Property)
Relates a requirement to a formal Constraint on a Property.
### Requirement specifies (Component contains Component)
Syntactic form of a Requirement specifying compositional structure.
### Requirement specifies (Component performs Function)
Syntactic form of a Functional Requirement.
### Requirement specifies (Component presents Interface)
Syntactic form of an Interface Requirement.
## Requirement refines Requirement
Illustrates relationships among Requirements at different levels of decomposition hierarchy.
## Environment influences Component
Illustrates effect of Environments on Component.
## Component induces Environment
Illustrates how Components may create Environments (e.g., thermal, RFI, etc.).
# Analysis Ontology Patterns
## Characterization characterizes ...
A general pattern for ascribing attributes to arbitrary model elements.
## Explanation analyzes/explains ...
A general pattern for explanatory bridges. An Explanation analyzes some model elements and explains others. The interpretation is that the analyzed elements, in the context of the Explanation itself, provide some justification or rationale for the explained elements. The canonical example of Explanation is allocation; a constraint on spacecraft mass can be allocated to a set of constraints on the masses of spacecraft subsystems. The Explanation would provide a rationale for the specific allocations.
# Project Ontology Patterns
## Stakeholder represents Concern
Illustrates the relation between Stakeholders and their Concerns. (A mission:Objective is a specialization of project:Concern.)
## Authority authorizes Authority
Illustrates how design and engineering authority is delegated, i.e., the Work Breakdown Structure.
## Authority produces Product
Illustrates the relation between Authorities (e.g., Work Packages) and the Products (e.g., specifications, analyses) they produce.
## Authority supplies SuppliedElement
Illustrates the relation between Authorities (e.g., Work Packages) and the SuppliedElements (e.g., Components) they supply.
## RealizedElement realizes RealizedElement
Illustrates a general relation between entities as specified by one Authority (e.g., a customer) and as realized by another (e.g., a supplier).
## DevelopedElement manifests DevelopmentState
Illustrates the stages of development (e.g., draft, preliminary, final) for an engineered article (e.g., Component, Product, Facility).
## Authority executes Process
Illustrates how Authorities (e.g., WorkPackages) conduct activities in the service of supplying a Mission (and its Components, Products, etc.) A Process is analogous to a Task in critical-path scheduling.
## Process invokes Process
Illustrates execution dependencies among Processes. Analogous to the task-subtask relationship in critical path scheduling.
## Process interchangesThrough InterchangePoint
Illustrates how a Process may interchange specific types of Deliverables.
## Interchange involves InterchangePoint
Illustrates how multiple Processes may cooperate to interchange Deliverables.
## Deliverable participatesIn Interchange
Illustrates how Deliverables are interchanged.
## InterchangePoint receives/delivers Deliverable
Illustrates a Process's directional interchanges of Deliverables.
# General Patterns
## Provenance
Systems Engineering is fundamentally a collaborative enterprise. Consequently, it is valuable if not essential to attribute knowledge in an ontological model to an author, or perhaps more precisely, an authority. Assertions do not carry their complete semantics alone; there is always some context required.
### Context
### Attribution and Authorization
