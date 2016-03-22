# Discussions towards clear specification of new funtionality

Before we dive into the new features, firstly some ground explanations and assumptions.

## Anatomy of a sparql query
A sparql-query is structured as follows:

1. **Prefix Declarations:**
 * BASE
 * PREFIX 
1. **Dataset Definition:**
 * FROM
 * FROM NAMED 
1. **Result Clause:**
 * SELECT
 * CONSTRUCT
 * DESCRIBE
 * ASK 
1. **Query Pattern:**
 * WHERE 
1. **Query Modifiers:**
 * ORDER BY
 * LIMIT
 * OFFSET
 * DISTINCT
 * REDUCED 

## Feature: Basic functions to address this anatomy
We will need to have the ability to parse the query into a graph, and subsequently query the graph for basic information in relation to the above anatomy. 

### Prefix Declaration 
**Parse the query**
* function: Parse the query into a (tree)graph
* input   : a string representation of a sparql query, in accordance to the [W3C SPARQL 1.1 specification](https://www.w3.org/TR/sparql11-overview/) 
* return  : the query as tree;

**Render with prefix expansion**
* function: on rendering an element in the tree, replace the prefix wioth its full namespace
* input   : This is an option to the existing render(), hence render(expansion=True) 
* return  : the rendered element, with its namespace expanded.

### Dataset Definition
Skipped for the moment, not applicable yet;  

### Result Clause -- by Paul
**Get the query result type**:  
* function: Get the type of result for this query, 
* return  : one out of {`SELECT`, `CONSTRUCT`, `ASK`, `DESCRIBE`}   

### Query Pattern -- by Paul
**Search for `tuple`s**:  
* function: Search for relevant [[tuples|FeatureRequests#definition-of-a-tuple-pattern]] `(s, p, o)` in the Query Pattern, such that at least one of the nodes in a tuple is:
  * EITHER prefixed with one of the input prefixes, 
  * OR matches exactly a node name "prefix:name"
  * OR member of the `BASE`.
* input   : a list of 
  * prefix:name patterns, where ':name' is optional, defining what is considered relevant,
  * OR none if all tuples are considered relevant;
* return  : a list of tuples, where each element of a tuple represents a node in the tree, or None if nothing is found. Note that, when assuming a tuple to represent a BGP, a BGP can always be reduced to a triple (`s`, `p`, `o`). Hence, the `,` and `;` constructs as allowed by sparql are removed in the resulting tuples.  


### Query Modifiers
**Search for value restrictions**:   
* function: search for restrictions that are [[associated|Examples#association-between-entity-and-restrictions]] with the given entity;
* input   : an entity, i.e., one of the nodes `s`, `p`, `o` of a `tuple`;
* return  : a list of [Relational Expression's](https://www.w3.org/TR/rdf-sparql-query/#rRelationalExpression).

### Association between entity and restrictions
An entity (or more precisely, one of the nodes `s`, `p`, `o` of a `tuple`), is considered to be _associated_ with a restriction (or more precisely, a [Relational Expression](https://www.w3.org/TR/rdf-sparql-query/#rRelationalExpression)), if a variable `?v` exists such that:
1. `?v` is bound to the entity (i.e., `?v` and the entity are part of at least one `tuple`), AND
1. `?v` is part of the restriction, i.e., 
  1. EITHER the restriction represents a node that has three child nodes, such that:
    1. one node represents a terminal [VAR] being `?v`, AND
    1. one node represents a terminal Conditional Operation,
  1. OR the restriction represents one node that has one child node that represents a [BuiltInCall]

There is an issue with this definition since this only captures the _direct_ association. _Indirect_ associations, where _?v_ and _?w_ exist such that _?v_ is bound to the entity, _?w_ is part of the restriction, and both are somehow associated, will not be matched with this definition. Note that this issue is of recursive nature. An example of an association between both `?v` and `?w` is:

```
?v rdf:value ?w .
...
FILTER (?w < 37.0)
```

### Definition of a `tuple` pattern

We assume for now that a `tuple` actually means a basic graph pattern ([BGP](https://www.w3.org/TR/rdf-sparql-query/#BasicGraphPatterns)). 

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

where:
* a `standard termination`, being either:
  * a dot `.`, a closing curly braces `}` or normal closing brace `)`, ending the tuple definition,
  * a semicolon `;`, to share its `subject` with the following binary `tuple` (p, o) (see: [common subjects](https://www.w3.org/TR/sparql11-query/#predObjLists)), or
  * a comma `,`, to share its `subject` `predicate` pair with the following unary `tuple` (o) that consists of one element (see: [common predicates](https://www.w3.org/TR/sparql11-query/#objLists)).
* a `blank node`:
  * acts as unnamed variables, only representing a `subject` or an `object`,
  * is represented either in **label form** `_:lblxyz` or in **abbreviated form** `[]`, 
  * and can occur in two different structure: see [Syntax for Blank Nodes](https://www.w3.org/TR/sparql11-query/#QSynBlankNodes).

We currently exclude the possibility of [RDF Collections](https://www.w3.org/TR/sparql11-query/#collections) to be part of a `tuple`.

The lexical definition is shown by its [[BNF generation rules|BNFGenerationRules]]

## Feature: matching patterns in the query tree

The purpose is to find a mechanism to match a specific pattern, i.e., a `tuple` in the sparql tree, without making use of the BNF of sparql. So we do not want the user of the parser to gain intimate knowledge of the language grammar, i.e., [sparql grammar](https://www.w3.org/TR/sparql11-query/#grammar), to search the graph for specific elements.


### Use of the `tuple`
Consider the following pseudo code that finds all the Literals in the query that are related to a known object "ns.TempInC":  

    INPUT:
    Qry: query
    OUTPUT:
    Qry: query, however with changed values 
    
    // parse the query
    tree = parseQuery(Qry)
    // fetch the tuples that match a specific "prefix:name" pattern. Without argument represent a wildcard
    tuples = tree.searchTuple("ns:TempInC")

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