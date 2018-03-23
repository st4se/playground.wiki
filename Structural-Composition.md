# Intent

The Structural Composition pattern is used to describe how a system is composed of constituent parts, which may be in turn further composed of other parts, etc. Note that this pattern applies only to homeomeric composition, in which the whole and its parts share some common kind. The breakdown of a mechanical assembly into mechanical parts is homeomeric, whereas a grouping of requirements by some category (e.g., environmental) is not, in the sense that the collection is not itself a requirement.

# Motivation

Engineering of complex systems nearly always involves a process of decomposition and delegation. The system itself is decomposed recursively into lower-level constituents with corresponding requirements, and design responsibility for those constituents is delegated to lower-level authorities (as conveyed by the Work Breakdown Structure). The Structural Composition pattern gives us the grammar to express the system decomposition. The canonical Structural Composition in Systems Engineering is the Product Breakdown Structure.

# Applicability

Many system properties of interest (e.g., mass, cost) can be defined recursively with reference to a structural composition. For example, the mass of a whole is the sum of the masses of its parts.

Note that structural compositions may have different interpretations in different contexts. For example a system may be decomposed into its physical parts, their parts, etc., as part of an assembly bill of materials. Alternatively, it may be decomposed into abstract performers of function where the parts do not necessarily represent physically distinct elements, but groupings of related function, e.g., attitude control, telecommunications, propulsion, etc. These two viewpoints are each a valid application of Structural Composition, but they are distinct uses of the pattern with distinct interpretations.

# Structure

[A graphical representation of the pattern.]

# Participants

The only class that participates in Structural Composition is _mission:Component_ (and, of course, any of its subclasses). No data properties are required, but any identifying properties (e.g., name) or properties pertinent to a particular compositional viewpoint (e.g., mass) may participate.

# Collaboration

[A description of object properties in the pattern and what they mean.]

# Consequences

[A description of the results, side effects, and trade offs caused by using the pattern.]

# Implementation

[A description of an implementation of the pattern; the solution part of the pattern.]

# Known Uses

[Examples of real usages of the pattern.]

# Related Patterns

[Other patterns that have some relationship with the pattern; discussion of the differences between the pattern and similar patterns.]
