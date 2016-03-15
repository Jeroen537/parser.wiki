# Discussions towards clear specification of new funtionality

# Feature: matching patterns in the query tree

The purpose is to find a mechanism to match a specific pattern in the sparql tree, without making use of the BNF of sparql. So we do not want the user of the parser to gain intimate knowledge of the language grammar, i.e., [sparql grammar](https://www.w3.org/TR/sparql11-query/#grammar), to search the graph for specific elements.

## Objective
The objective of the task is to find a `tuple` pattern.

## Definition of a `tuple` pattern

Although we probably imply the same, we do not want to define a `tuple` as RDF-triples, but in terms of the structure of the sparql-graph, as follows.

We define a `tuple` (s, p, o) as a pattern that:
* occurs within a `TriplesBlock`<sup>(1)</sup>;
* consists, in its rendering separated by spaces, of either:
  * three elements, 
    * the first representing the `subject`
    * the second representing the `property` 
    * the third representing the `object`
    * terminated by `standard termination`
  * two elements,
    * the first representing the `property` 
    * the second representing the `object`
    * the `subject` being defined by:
      * either a `blank node` (in *label form* `_:lblxyz` or in *abbreviated form* `[]`)
      * or the subject from its enclosing `tuple`
    * terminated by `standard termination`
  * one element,
    * representing the `object`
    * the `property` being defined by the property from its enclosing `tuple`
    * the `subject` being defined by:
      * either a `blank node` (in *label form* `_:lblxyz` or in *abbreviated form* `[]`)
      * or the subject from its enclosing `tuple`
    * terminated by `standard termination`


`standard termination` refers to:
* a dot `.`, ending the tuple definition.
* a '}', ending the tuple definition.
* a semicolon `;`, to share its `subject` with the following binary `tuple` (p, o) (see: [common subjects](https://www.w3.org/TR/sparql11-query/#predObjLists)).
* a comma `,`, to share its `subject` `predicate` pair with the following unary `tuple` (o) that consists of one element (see: [common predicates](https://www.w3.org/TR/sparql11-query/#objLists)).

`blank node` act as variables https://www.w3.org/TR/sparql11-query/#QSynBlankNodes
   
We currently exclude the possibility of [RDF Collections](https://www.w3.org/TR/sparql11-query/#collections) to be part of a `tuple`.


# Pseudocode

    tree = parseQuery(query)
    Tc = tree.searchElement("ns:TempInC")
    if Tc is empty: end
    var = Tc.getSubjectPath()

    newValue = EDOAL.entity.transformation(var.value())
    var.update(newValue)
 

***
<sup>(1)</sup> Unfortunately, we need to use in the definition the terms from the sparql BNF.