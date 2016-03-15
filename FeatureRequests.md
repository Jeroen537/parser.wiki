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
    * the first representing the `subject`,
    * the second representing the `property`, 
    * the third representing the `object`, and
    * terminated by `standard termination`.
  * two elements,
    * the first representing the `property`, 
    * the second representing the `object`,
    * the `subject` being defined by:
      * either a `blank node`,
      * or the subject from its enclosing `tuple`, and
    * terminated by `standard termination`.
  * one element,
    * representing the `object`,
    * the `property` being defined by the property from its enclosing `tuple`,
    * the `subject` being defined by:
      * either a `blank node`,
      * or the subject from its enclosing `tuple`, and
    * terminated by `standard termination`.

Supporting definitions refer to:
* a `standard termination`, being either:
  * a dot `.`, ending the tuple definition,
  * a '}', ending the tuple definition,
  * a semicolon `;`, to share its `subject` with the following binary `tuple` (p, o) (see: [common subjects](https://www.w3.org/TR/sparql11-query/#predObjLists)), or
  * a comma `,`, to share its `subject` `predicate` pair with the following unary `tuple` (o) that consists of one element (see: [common predicates](https://www.w3.org/TR/sparql11-query/#objLists)).
* a `blank node`, which:
  * act as unnamed variables, only representing a `subject` or an `object`
  * are represented either in  *label form* `_:lblxyz` or in *abbreviated form* `[]`, and
  * and can occur in two different structure: see [Syntax for Blank Nodes](https://www.w3.org/TR/sparql11-query/#QSynBlankNodes)

We currently exclude the possibility of [RDF Collections](https://www.w3.org/TR/sparql11-query/#collections) to be part of a `tuple`.


## Use of the `tuple`
Consider the following pseudo code:  

    // parse the query
    tree = parseQuery(query)
    // fetch the tuples that match a specific pattern; arg=None or arg unspecified represent a wildcard
    tuples = tree.searchTuple(s = None, p = None, o = "ns:TempInC")

    if tuples is empty: end

    // iterate over the tuples
    for t in tuples
        // do something with this tuple
        render(t)


Subsequently, we need to get the values that are mentioned in the query. The tuple and the value have in common a variable that is bound in the tuple, and used in the relational expression. A definition for this is $TBD. Based on this, we can then finalise the conversion as:

    var = t.s                                         // here the magic happens
    newValue = convertFromCtoF(var.value())           // my particular conversion operation
    var.value.update(newValue)                        // already existing method to change, in place, an element
 

***
<sup>(1)</sup> Unfortunately, we need to use in the definition the terms from the sparql BNF.