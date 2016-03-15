# Example sparql query

We make use of the following example sparql query:

    PREFIX ns:     <http://ds.tno.nl>  
    PREFIX foaf:   <http://xmlns.com/foaf/0.1/>  
    PREFIX xsd:    <http://www.w3.org/2001/XMLSchema>  
  
    SELECT ?p ?t WHERE  
    {  
        ?p a foaf:Person .  
        ?p ns:hasTemp ?t .  
        ?p ns:hasAge ?a .  
         ?t a ns:TempInC .  
         FILTER ( (datatype(?t) = xsd:float) &&  
                     ( ?t > 37.0 ) &&  
                     ( ?a < 37.0 )   
                 ).  
    }  

# Example 1 - Translating a subject or object into another one
# Purpose

To translate a class, representing temperature and named `temperature`, to a class that also represents temperature, but named differently as `Temperatuur`.

