# Patterns Are More Useful Than Definitions

## Introduction

One persistent but unhelpful idea, often stated as if it were beyond question, is that in order to have a fruitful discussion of anything, we must first "define our terms". In fact, beginning by defining terms is a almost guaranteed to get bogged down in (literally) interminable philosophical wrangling without communicating very much. Herbert Spencer said as much 150 years ago:

> A preliminary conception, indefinite but comprehensive, is needful as an introduction to a definite conception. A complex idea is not communicable directly, by giving one after another their component parts in their finished forms; since if no outline pre-exists in the mind of the recipient those component parts will not be rightly combined. Much labor has to be gone through which would have been saved had a general notion, however cloudy, been conveyed before the distinct and detailed delineation was commenced. [_First Principles_, 1867]

Complex ideas (and systems engineering certainly embodies complex ideas) cannot be communicated by merely enumerating definitions of terms.

Karl Popper, in his _Two Kinds of Definitions_ (1945) discussed the distinction between _essentialist_ and _nominalist_ definitions:
>While we may say that the essentialist interpretation reads a definition 'normally', that is to say, from _the left to the right_, we can say that a _definition_, as it is _normally used in modern science, must be read back to front, or from the right to the left_; for it starts with the defining formula, and asks for a short label for it. Thus the scientific view of the definition 'A puppy is a young dog' would be that it is an answer to the question '_What shall we call_ a young dog?' rather than an answer to the question '_What is_ a puppy?'

That is, a definition establishes a name for a concept but the meaning belongs to the concept, not to the name.

>[A] definition cannot establish the meaning of a term any more than a logical derivation can establish the truth of a statement; both can only shift this problem back. The derivation shifts the problem of truth back to the premises, the definition shifts the problem of meaning back to the defining terms (i.e., the terms that make the defining formula). But these, for many reasons, are likely to be just as vague and confusing as the terms we started with; and in any case, we should have to go on to define them in turn; which leads to new terms which too must be defined. And so on, to infinity. One sees that the demand that all our terms should be defined is just as untenable as the demand that all our statements should be proved.

While these observations of Spencer and Popper might convince us that collecting definitions is not a good use of our time and effort, they don't offer much in the way of advice for what we should do.

Richard Feynmann's _Lectures on Physics_ (Vol. 1, 1960) offers an informative example:
>It is important to realize that in physics today, we have no knowledge of what energy _is_. We do not have a picture that energy comes in little blobs of a definite amount. It is not that way. However, there are formulas for calculating some numerical quantity, and when we add it all together it gives "28"&mdash;always the same number. It is an abstract thing in that it does not tell us the mechanism or the _reasons_ for the various formulas.

When Feynmann says "we have no knowledge of what energy _is_", he is referring specifically to an essentialist definition (_esse_ is Latin for "to be"). Lacking that knowledge, however, is no obstacle for a physicist. Instead of trying to define what energy is, Feynmann turns instead to practicalities: energy is a quantity that can be calculated in various ways for various scenarios. For example, a body with mass _m_ moving at speed _v_ is said to have (kinetic) energy &frac12;_mv_<sup>2</sup>. This a nominalist definition. It simply says we are going to call the quantity &frac12;_mv_<sup>2</sup> _kinetic energy_ (without yet explaining why that quantity is interesting enough to warrant a name). Only after we have understood other things (e.g., conservation laws, relation between potential and kinetic energy) will we understand that. Such understanding does not come from definitions of terms.

The practical guidance is not to worry about the "real" meaning of words (whatever that is), but instead to discover and say things that are true and introduce notation as required to make it easier to do so. We elaborate this idea further below.

## The Challenge of Engineering Ontologies

One fundamental difference between science and engineering is that the ultimate aim of science is to understand the world and the ultimate aim of engineering is to change the world. Of course, these notions are related: in a scientific experiment one changes the world (under controlled conditions) to know it better, and engineers use knowledge, and particularly scientific knowledge, to effect change. But the difference is important for our ontology development effort.

Scientific ontologies attempt to describe the natural world as it is. If that turns out to be complex and unsystematic (as biology certainly is), the scientific ontologist’s duty is to account for that. Engineering ontologies, on the other hand, are not about the natural world, or in any case the natural world that is independent of human creation. We are not mere ethnographers attempting to catalog the artifacts of the engineering process. Our goal is more ambitious, but (ironically) easier. We aim to advance the practice of systems engineering by discovering, by appeal to both theory and practice, a set of fundamental concepts and properties for expressing systems engineering knowledge concisely, unambiguously, and completely (for some definition of completeness). These ontologies will give us a language for describing systems, but perhaps more importantly, a language for describing an engineering process as sequences of operations that advance a body of knowledge from one definite state to another.

Karl Marx suumed it up concisely (_Theses on Feuerbach_, 1845):
>The philosophers have only interpreted the world, in various ways; the point is to change it.

We don't need to interpret the world of system engineering. We already know it is irregular, _ad hoc_, idiosyncratic, and lacking in doctrinal rigor. We're not going to fix that by searching in vain for some common core upon which there is widespread agreement; there is no existing consensus to be discovered. Instead, we must construct a rigorous and powerful practice and build consensus for that.

One other bit of useful advice from Edsger Dijkstra (_On the role of scientific thought_, 1974):
>The proper technique is clearly to postpone the concerns for general acceptance until you have reached a result of such a quality that it deserves acceptance. It is the significance of your message that should justify the care that you give to its presentation, it may be its "unusualness" that makes extra care necessary. And, secondly, what is "general"? Has Albert Einstein failed because the Theory of Relativity is too difficult for the average highschool student?

## An Example

Let us consider the notion of _requirement_, which is traditionally of central importance in systems engineering. There are various definitions of _requirement_ that we might consult, but rather than attempt to demark its essence, let's instead state some facts that we believe are (or ought to be) true about requirements in general. (Recall that we are first trying to develop a useful _concept_ of _requirement_; if, after analysis, our concept appears to be useful, then we will work to build consensus for it.)

Consider this initial statement:
>A requirement specifies a constraint on a property that characterizes some component of an engineered system.

Immediately we see some candidate classes: _Requirement_, _Constraint_, _Property_, _Component_. (We defer System for the time being.) Without attempting to define them yet, let's add them to an ontology:

![](https://github.com/st4se/playground/blob/master/images/classes-1.png)

There are also some obvious candidate object properties: _specifies_, _constrains_, _characterizes_.

![](https://github.com/st4se/playground/blob/master/images/properties-1.png)

Our statement suggests object property domains and ranges:

![](https://github.com/st4se/playground/blob/master/images/characterizes-1.png)
![](https://github.com/st4se/playground/blob/master/images/constrains-1.png)
![](https://github.com/st4se/playground/blob/master/images/specifies-1.png)

Obviously, we will need to create a set of data properties that serve as identifiers for requirements, constraints, properties, and components. We will need to create properties to store, for example, the natural-language text of a requirement. And so on.

I claim that any experienced systems engineer would understand the gist of what we're getting at here. The words we chose (e.g., Requirement, Constraint, etc.) obviously convey general some general notions, but the semantic precision comes from the graph relating concepts to object properties via domains and ranges. That is, we have established that it is meaningful to say

>Requirement _R<sub>1</sub>_ specifies Constraint _Cs<sub>1</sub>_.
<br>Constraint _Cs<sub>1</sub>_ constrains Property _P<sub>1</sub>_.
<br>Property _P<sub>1</sub>_ characterizes Component _Co<sub>1</sub>_.

(Although it may seem that we have also established that it is _not_ meaningful to say, for example:

>Requirement _R<sub>2</sub>_ constrains Component _Co<sub>2</sub>_.

doing so requires some additional ontological housekeeping, namely, declaraing Requirement, Constraint, Property, and Component to be mutually disjoint. We do not address this issue further here.)

Having formalized one simple statement about requirements into a graph of relationships, we can immediately observe that we have identified a modeling _pattern_ that conveys notions of completeness and well-formedness in an ontological description. Given any requirement, we should be able to find the component upon which it is binding by following the chain (_specifies_, _constrains_, _characterizes_). We have just identified a useful bit of reasoning, and in some sense the pattern is the necessary model content for the reasoning to be sound and complete. We can even formalize the defintion of _binds_ in our ontology using a SWRL rule:

>specifies(?r, ?co) ^ constrains(?co, ?p) ^ characterizes(?p, ?co) -> binds(?r, ?co)

We can now formalize one aspect of the systems engineering process: a requirements specification for Component _c_, whether in the form of a document or not, contains those requirements and only those requirements _R<sub>i</sub>_ such that _R<sub>i</sub>_ binds _c_.

We might also observe that parts of our pattern may serve as patterns in their own right. For example, the relationship between a constraint and the property it constrains is more general than its use in the context of a requirement. That same construct chould be used to describe a design-phase allocation of mass to sub-assemblies, for example.

The constraint pattern such it is now is clearly not complete, but we can elaborate it by the same technique used for requirements: say something that seems to be true and and useful, then try to formalize it. For example (taking a simple case for illustrative purposes):

>A constraint expresses an order relation between a quantity and a value.

This suggests we need to define concepts _OrderRelation_, _Quantity_, and _QuantityValue_ and object properties _hasOrderRelation_ and _hasQuantityValue_ with domain _Constraint_ and ranges _OrderRelation_ and _QuantityValue_, respectively. (Because we are literate engineers, we recognize that the concepts we're suggesting here are well-established in mathematics and metrology. Consequently, we use their well-established names.)

Because we want to use our constraint pattern in the requirement pattern, we need to further specify that every Property is a Quantity (and is therefore expressible as a number and a reference). Thus we need properties _hasNumber_ and _hasReference_. And so on.

Of course, nothing prevents us for attempting to summarize the formal meaning of any ontological concept or property in a short natural langauge précis. But this précis is not _the_ definition of the concept or property. It is at best a somewhat less precise statement of the formal semantics in the ontology.

We do not need to belabor the point. Simply stating and formalizing two sentences, one about requirements, the other about constraints, was enough to initiate direct, practical ontology-building in the form of patterns that can support reasoning and yield real-world value. These patterns in turn suggest other patterns. We did not need to ponder, much less answer, essentialist questions like "What exactly is a requirement?" This is the way forward.