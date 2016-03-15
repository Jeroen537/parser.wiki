# Example sparql query

## Purpose
The scenario is to support an application that monitors all patients that are deemed critical. This particular query selects a predetermined subset of those patients that (i) are less than 5 months old, i.e., newborns, and (ii) have a temperature measure that is higher than 37.0 degrees Centigrade. Hence, prior knowledge defines the correct interpretation of the values that are put into the query. 

## Query specification
We make use of the following example sparql query:

    PREFIX ns:     <http://ds.tno.nl>  
    PREFIX foaf:   <http://xmlns.com/foaf/0.1/>  
    PREFIX xsd:    <http://www.w3.org/2001/XMLSchema>  
  
    SELECT ?p ?t WHERE  
    {  
        ?p a foaf:Person .  
        ?p ns:hasTemp ?t .  
        ?p ns:hasAge ?a .  
         FILTER ( ( ?t > 37.0 ) &&  
                  ( ?a < 5.0 )   
                 ).  
    }  


