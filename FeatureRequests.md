# Discussions towards clear specification of new funtionality

# Feature: matching patterns in the query tree

The purpose is to find a mechanism to match a specific pattern in the sparql tree, without making use of the BNF of sparql. So we do not want the user of the parser to gain intimate knowledge of the language grammar, i.e., [sparql grammar](https://www.w3.org/TR/sparql11-query/#grammar), to search the graph for specific elements.

## Objective
The objective of the task is to find a `tuple` pattern.

## Definition of a `tuple` pattern

Although we probably imply the same, we do not want to define a `tuple` as RDF-triples, but in terms of the structure of the sparql-graph. Therefore, I assume for now that a `tuple` actually means a basic graph pattern [BGP)[https://www.w3.org/TR/rdf-sparql-query/#BasicGraphPatterns]

We define a `tuple` (s, p, o) as a pattern that:
* occurs within a `TriplesBlock`<sup>(1)</sup>;
* represents a single `subject`, `property` and `object`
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
Consider the following pseudo code that finds all the Literals in the query that are related to a known object "ns.TempInC":  

    INPUT:
    Qry: query
    OUTPUT:
    Qry: query, however with changed values 
    
    // parse the query
    tree = parseQuery(Qry)
    // fetch the tuples that match a specific pattern; arg=None or unspecified represent a wildcard
    tuples = tree.searchBGP(s = None, p = None, o = "ns:TempInC")

    if tuples is empty: end

    // initialise the list of variables
    Vars = nil
    // iterate over the tuples
    for t in tuples
        // Do something with this tuple

Subsequently, we need to get the values that are mentioned in the query. The tuple and the value have in common a variable that is bound in the tuple, and used in the relational expression. Therefore, we need to find the variables that are directly related to this tuple:

        // Find all variables in this tuple
        if isVariable(t.s): Vars.add(t.s)
        if isVariable(t.p): Vars.add(t.p)
        if isVariable(t.o): Vars.add(t.o)
        
        // First, find each expression that contains the variables
        foreach v in Vars
            exs = tree.searchExpression(v)
            foreach e in exs
                // over different expressions, e can point to the same value. 
                // ToDo: remove duplicates
                newVal = convertFromCtoF(e.value())           // my particular conversion operation
                e.value.update(newVal)                      // already existing method to change, in place, an element
 

***
<sup>(1)</sup> Unfortunately, we need to use in the definition the terms from the sparql BNF.