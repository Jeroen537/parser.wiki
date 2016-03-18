# Example sparql query

## Purpose
The scenario is to support an application that monitors all patients that are deemed critical. This particular query selects a predetermined subset of those patients that (i) are less than 5 months old, i.e., newborns, and (ii) have a temperature measure that is higher than 37.0 degrees Centigrade, i.e., are suffering from fever. Newborns are considered critical patients since their temperature can change in a very short time. Any value above normal therefore can become potentially lethal in a matter of minutes. 


## Query specification

### Input query
The following query is considered semantically naive, since a prior knowledge defines the correct interpretation of the values that are put into the query. This implies that the range of `ds:hasTemp` is interpreted in units of Centigrades, and the range of `ds:hasAge` is interpreted in months.

    PREFIX ds:     <http://ds.decimalunits.eu>  
    PREFIX foaf:   <http://xmlns.com/foaf/0.1/>  
    PREFIX xsd:    <http://www.w3.org/2001/XMLSchema>  
  
    SELECT ?p ?t WHERE  
    {  
        ?p a foaf:Person .  
        ?p ds:hasTemp ?t .  
        ?p ds:hasAge ?a .  
         FILTER ( ( ?t > 37.0 ) &&  
                  ( ?a < 5.0 )   
                 ).  
    }  

Hence, depending on the database that we are querying, we need to transform the values into corresponding values in relation to the units that are applied in the particular databases. In short, we need to transform the values from Centigrades to Fahrenheit. 

### Output query
After transformation, the output query should result in a data set that refer to the same individuals in the Universe of Discourse as the first query results. That implies that the transformation does not add more individuals (i.e., loosen the restrictions), nor should it leave out individuals (i.e., tighten the restrictions). This database has defined its range for `is:hasTemp` in units of Fahrenheit. Assume the range for `is:hasAge` to remain identical, i.e., months, then the output query should look like:


    PREFIX is:     <http://is.imperialunits.uk>  
    PREFIX foaf:   <http://xmlns.com/foaf/0.1/>  
    PREFIX xsd:    <http://www.w3.org/2001/XMLSchema>  
  
    SELECT ?p ?t WHERE  
    {  
        ?p a foaf:Person .  
        ?p is:hasTemp ?t .  
        ?p is:hasAge ?a .  
         FILTER ( ( ?t > 98.6 ) &&  
                  ( ?a < 5.0 )   
                 ).  
    }  

## Alignment
In order to convert the query, we need to have an alignment that tells the mapping that should apply. Basically, such alignment consists of a number of mappings, each of which specifying a tuple (_E1_, _E2_, _ER_, _T_) that comprises a pair of input and output entities _E1_ and _E2_, the relation that holds between them _ER_, and the transformation _T_ that individuals should experience. The transformation contains both the forward conversion and its inverse, if possible.

```sparql
    Align:
        Map: M1
            E1: ns:hasTemp
            E2: is:hasTemp
            ER: equivalence
            T:  
                forward: E2.range = E1.range * 9/5 + 32.0
                backward: E1.range = (E2.range - 32.0) * 5/9
        Map: M2
            E1: ns:hasAge
            E2: is:hasAge
            ER: equivalence
            T:  -
```
This alignment provides sufficient information to translate the query.  

## Translation algorithm
### Anatomy of a spraql query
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

Since we will base the translation on the query, we will need to find the relevant stuff in the query. Let's use this particular query to drive our process, as follows:

1. From the **Prefix Declarations**, we need to get all prefixes that are of relevance to the transformation. Relevance here is defined as: (i) not representing a generic namespace, e.g., `PREFIX`es about `rdf`(`s`), `foaf` and `owl`, and (ii) all the `BASE` parts. In this specific example, we are only interested in stuff that is prefixed with `ds:`;
1. For now, we skip the **Dataset Definition**, since that is not relevant in our example;
1. From the **Result Clause**, we currently assume that we only operate on `SELECT` clauses. Still, this is something that we would like to check first;
1. The **Query Pattern** represents one of the more interesting parts. 
  1. A query clause always consists of so called Basic Graph Patterns (BGP). Notwithstanding syntactic sugar that is allowed for a BGP, it can always be reduced to a triple (`s`, `p`, `o`). 
  1. Any of the three nodes in a triple may be represented as a variable. 
  1. Any of the three nodes are either a variable, or prefixed with either a `BASE` or a `PREFIX`.
  1. Only BGP's that contain a relevant prefix are of interest to the transformation. In our example that would be the BGP's `?p is:hasTemp ?t .` and `?p is:hasAge ?a .`;
1. The **Query Modifiers** potentially contain constraints to the domain or range of the entities. In such cases, these constraints need to be (i) identified, and (ii) associated with the entity that it concerns. In our example, we are interested in the constraint `?t > 37.0`, and its association with `ds:hasTemp`. Although the alignment says otherwise, the other constraint about the `ds:hasAge` should in principle be identified and associated as well; it will be removed as irrelevant only in a later stage.

### Functional requirement
In order to follow the above steps, we will need to have the ability to parse the query into a graph, and subsequently query the graph for the following aspects. We will refer the requirements to the steps above as Req-_XX_._N_, where _XX_ refers to the sparql structure, and _N_ identifies the unique requirement for that structure:

**Req-PD.1**: 
* function: Parse the query, 
* return  : the query as tree;

**Req-PD.2**: there is no need, yet, for identifying the relevant prefixes, since these are (i) known to by the alignment, and (ii) introduce state to the parser, which should be deferred as long as possible;  

**Req-DD**  : Skipped for this case;  

**Req-RC.1**:  
* function: Get the type of result for this query, 
* return  : one out of {`SELECT`, `CONSTRUCT`, `ASK`, `DESCRIBE`}   

**Req-QP.1**:  
* function: Search for relevant BGP's, 
* input   : a list of prefixes for what is considered relevant, 
* return  : a list of `(s, p, o)`, with `s`, `p`, `o`, as nodes, where for each BGP at least one of the nodes is either prefixed with one of the input prefixes, or member of the `BASE`.   

**Req-QM.1**:   
* function: search for restrictions that are [[associated][Examples#association-between-entity-and-restrictions] with the given entity;
* input   : an entity, i.e., one of the nodes `s`, `p`, `o` of a BGP;
* return  : a list of [Relational Expression's](https://www.w3.org/TR/rdf-sparql-query/#rRelationalExpression).

### Association between entity and restrictions
An entity (or more precisely, one of the nodes `s`, `p`, `o` of a BGP), is considered to be _associated_ with a restriction (or more precisely, a [Relational Expression](https://www.w3.org/TR/rdf-sparql-query/#rRelationalExpression)), if a variable `?v` exists such that:
1. `?v` is bound to the entity (i.e., `?v` and the entity are part of at least one BGP), AND
1. `?v` is part of the restriction, i.e., 
  1. EITHER the restriction represents a node that has three child nodes, such that:
    1. one node represents a terminal [VAR] being `?v`, AND
    1. one node represents a terminal Conditional Operation,
  1. OR the restriction represents one node that has one child node that represents a [BuiltInCall]

There is an issue with this definition since this only captures the _direct_ association. _Indirect_ associations, where _?v_ and _?w_ exist such that _?v_ is bound to the entity, _?w_ is part of the restriction, and both are somehow associated, will not be matched with this definition. Note that this issue is in fact a recursive issue. An example of a non-recursive issue is an association between both such as

```
?v rdf:value ?w
...
FILTER (?w < 37.0)
```

### Pseudocode for a translation

TBD