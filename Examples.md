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

Since we will base the translation on the query, we will need to find the relevant stuff in the query. Let's use this particular query to drive our process, as follows:

1. From the **Prefix Declarations**, we need to get all prefixes that are of relevance to the transformation. Relevance here is defined as: (i) not representing a generic namespace, e.g., `PREFIX`es about `rdf`(`s`), `foaf` and `owl`, and (ii) all the `BASE` parts. In this specific example, we are only interested in stuff that is prefixed with `ds:`;
1. From the **Result Clause**, we currently assume that we only operate on `SELECT` clauses. Still, this is something that we would like to check first;
1. The **Query Pattern** represents one of the more interesting parts. In our example the relevant tuples would be the BGP's `?p is:hasTemp ?t .` and `?p is:hasAge ?a .`;
1. The **Query Modifiers** potentially contain constraints to the domain or range of the entities. In such cases, these constraints need to be (i) identified, and (ii) associated with the entity that it concerns. In our example, we are interested in the constraint `?t > 37.0`, and its association with `ds:hasTemp`. Although the alignment says otherwise, the other constraint about the `ds:hasAge` should in principle be identified and associated as well; it will be removed as irrelevant only in a later stage.


### Pseudocode for a translation

TBD