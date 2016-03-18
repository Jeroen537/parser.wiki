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
After transformation, the output query should result in a data set that refer to the same individuals in the Universe of Discourse as the first query results. That implies that the transformation does not add more individuals (i.e., loosen the restrictions), nor should it leave out individuals (i.e., tighten the restrictions). This database has defined its range for `is:hasTemp` in units of Fahrenheit. Assume the range for `is:hasAge` to remain identical, i.e., months.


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