Unless stated otherwise all data is JSON  
    header: {
        'Content-Type': 'application/json'
    }

#`/fragments`
## `POST`
###Request
    *body*: {
        data
    }

###Response
    fragmentState: 'created',
    fragmentId: fName

fName is the file where the data is stored. Given by node-uuid::v4
The elem with the data should have its id set to the uuid.

##`PUT`
###Request
    *path*: fragment id
    *body*: {
        data
    }

###Response
    fragmentState: 'updated',
    fragmentId: fName

##`GET`
###Request
    *path*: fragment id
###Response
    data

##`SEARCH`
###Request
    *body*: {
        query
    }

###Response
    results: [matches],
    start: ,
    len