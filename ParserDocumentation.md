# Accessing the parser library

Import the relevant library:  
`from sparqlparser.grammar import *`


# Parsing the sparql query

Assume `query` to represent the above sparql query as `string`. Then we can get the parsed tree by:  

    tree = parseQuery(query)

or `None` if the query does not follow the sparql production rules from the [W3C standard definition](http://www.w3.org/TR/sparql11-query/)

A full overview of the tree can be seen by `tree.dump()`, however, notwithstanding its practical use, this is not the way to follow to construct your code for addresing parts of the sparql-query.  

# Searching the parsed tree

Any element from the tree can be provided by searching for it:

    elements = tree.searchElements(label=None, element_type=None, value=None, labeledOnly=False)

The parameters to this method are:

* `label`: part of the search pattern that works on the name of the label; only elements with label other than `None` are included; `label=None` specifies this search criterion to act as wild card;
* `element_type`: part of the search pattern that specifies the type that an element needs to have for an element to be included in the search results. Again, specifying `None` results in a wild card for this search criterion;
* `value`: part of the search pattern that matches the value of the element. Again, specifying `None` results in a wild card for this search criterion;
* `labeledOnly`: some elements in the tree have been defined a private identifier by the parser implementation (*TODO* explain this at an additional help-page). When specified to `True`, this search criterion filters the search result to only include elements with such private identifier. When specified as `False`, this filter option is ignored.

This method returns a list of elements as `[label("value"), label2("other value")]`, or `None `if not found. 

# The element as tree node

Every element that is being returned, represents a node in the parse tree.  