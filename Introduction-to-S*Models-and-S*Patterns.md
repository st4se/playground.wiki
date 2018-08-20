What is the smallest model of a system, for purposes of engineering and science? 

The __S&ast;Metamodel__ is a metamodel (that is, a model of other models) chosen to contain the smallest set of ideas that have been found necessary for the historical purposes of engineering and science, to represent systems over their life cycles. 

Any model that conforms to the S&ast;Metamodel is called an __S&ast;Model__. 

Note that the above is independent of the use of any specific modeling language, and intended to be compatible with the use of substantially all contemporary modeling languages. That is, S&ast;Models can be represented in OMG SysML, IDEF, OPM, or other specific modeling languages. The S&ast;Metamodel is intended to be the smallest framework of ideas (including their relationships and properties) required for purposes of engineering or science. (For more on connection to specific languages, refer to S&ast;Mappings in later section.) 

Like all models, S&ast;Models need only be as big in scope as necessary for their intended purpose. So, an S&ast;Model could represent nothing more than the information describing removal of an automobile tire, saying nothing about the rest of a car or its life cycle. But, an S&ast;Model could also represent the entire vehicle, for purposes of, say, specifying requirements, high level design, tracing of design to requirements, analysis of failure modes and effects, etc.  

An __S&ast;Pattern__ is an S&ast;Model that represents a family (collection, product line, archetype, class, species) of similar systems. An S&ast;Pattern is made up of the very same S&ast;Metamodel elements as any other S&ast;Model. For example, a model of an Automobile can be made general enough to represent more than one specific type of car; a model of an Aircraft can be made general enough to represent more than one specific type of plane. 

S&ast;Patterns describe recurrences that appear across S&ast;Models. This can occur in different ways:

1. Multiple appearances of a single, smaller S&ast;Pattern may appear repeatedly within a single S&ast;Model. An example would be Networked Electronic Control Modules (ECMs) appearing multiple times in single Vehicle.

2. A larger S&ast;Pattern may appear as different configurations of a single system, such as a Vehicle S7ast;Pattern, configured as an Ambulance, Delivery Truck, Passenger Vehicle, or Armored Car. 
