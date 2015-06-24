# AskNature 2.0 - Client Architecture

## Architecture
AskNature 2.0 uses Facebook's React framework to provide user interface components.

## Stores
Stores are defined to handle the two types of data fetched from the server: lists and individual records. Lists and individual record stores allow the following actions:

```
    FETCH: called when a fetch is initiated
    FETCH_SUCCESS: called when a fetch returns successfully
    FETCH_ERROR: called when an error occurs while fetching
    INITIALIZE: called to initialize an individual store with restricted data from a list store
    UPDATE: called to update a property when a change is made in the editing interface
    COMMIT: called to commit a set of attribute changes to the server
    COMMIT_SUCCESS: called when a commit finishes successfully
    COMMIT_ERROR: called when an error occurs in a commit; most likely a schema violation
    ADD_RELATIONSHIP: called to add a relationship item to a given relationship field
    REMOVE_RELATIONSHIP: called to remove a relationship from a given relationship field
    SET_RELATIONSHIP: called to set a one-to-many relationship
    DELETE_SUCCESS: called when a delete request is successful
    CREATE: called when a create is requested
    GET_ALL: called to get a list of objects
```

## Actions
The React actions also follow the actions list exposed above, but have different signatures:
```
setList = function(focus)
getList = function(callback)
getListPaginated = function(entity, index, size, sortCol, asc, filter, callback)

initialize = function(type, initialData)
fetch = function(type, masterid)
update = function(data)
removeRelationship = function(field, data)
addRelationship = function(field, data)
setRelationship = function(field, data)
commit = function(fields)
del = function(type,masterid)
create = function(type)
```
The arguments to these methods are documented inline in the actions files.