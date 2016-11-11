#`/fragments`
## `POST`
###Request
Send JSON  
Set header: `'Content-Type': 'application/json'`  
Information to be sent in an object. Key of `data`

###Response
The server will respond with JSON:
    fragmentState: 'created',
    fragmentId: fName

fName is the file where the data is stored. Given by node-uuid::v4
The elem with the data should have its id set to the uuid.

#Issues
Doesn't handle updates yet.