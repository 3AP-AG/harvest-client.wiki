# Harvest JSON to classes

With the Domain object we need to map the fields of a JSON response directly. Harvest flattens object relationships in their responses, so that e.g. if there is a chain of objects A -> B -> C, GET on A would return the id of B and the id of C in the response, so you can GET C directly without going through B. 

Here is what it looks like: 

[[https://github.com/3AP-AG/harvest-client/blob/develop/design/img/rest_diagram_flat.png]]

If you unflatted the diagram (do no show the arrow A -> C if A -> B -> C are connected):

[[https://github.com/3AP-AG/harvest-client/blob/develop/design/img/rest_diagram_unflat.png]]

If you further hide the *Assignment classes for a moment, you get this more readable version:

[[https://github.com/3AP-AG/harvest-client/blob/develop/design/img/rest_diagram_unflat_simple.png]]

# harvest-client Diagrams

## Api classes

[[https://github.com/3AP-AG/harvest-client/blob/develop/design/img/api_service.png]]

## Exceptions

[[https://github.com/3AP-AG/harvest-client/blob/develop/design/img/exceptions.png]]

