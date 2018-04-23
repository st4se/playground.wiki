# Mission Ontology Patterns
## Objective aggregates Objective
Illustrates how a set of Objectives to be achieved may relate to each other.
## Mission pursues Objective
Illustrates how a set of Missions may be planned to achieve a set of Objectives.
## Mission deploys Component
Illustrates how a Mission deploys a set of top-level Components (sometimes called _Systems_) corresponding to its top-level design and implementation choices. 
## Component contains Component
# Illustrates how a Component may be composed of other components. The meaning of _contains_ is context-dependent, but it is always an inverse-functional property. Within a given context, a Component may be contained in at most one Component.
## Component aggregates Component
# Illustrates how a Component may be an aggregation of other components. The meaning of _aggregates_ is context-dependent, but it is not an inverse-functional property. Within a given context, a Component may be aggregated in more than one Component.
## Component presents Interface
Illustrates how the externally-visible properties of a Component are organized and described.
## Junction joins Interface
## {Component, Mission} performs Function
## Function invokes Function
## {Item, Flow} traverses Junction
## Interface {transfersIn, transfersOut} {Item, Flow}
## Requirement Specification
## Requirement specifies (Constraint constrains Property)
### Requirement specifies (Component contains Component)
### Requirement specifies (Component performs Function)
### Requirement specifies (Component presents Interface)
## Requirement refines Requirement
## Environment influences Component
## Component induces Environment
# Analysis Ontology Patterns
## Characterization characterizes ...
## Explanation analyzes ...
## Explanation explains ...
# Project Ontology Patterns
## Stakeholder represents Concern
# General Patterns
## Context
## Attribution and Authorization
