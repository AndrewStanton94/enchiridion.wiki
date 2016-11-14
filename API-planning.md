#API
The server that will store the users data.

##Methods
* `GET`     Retrieve content
* `POST`    Create
* `PUT`     Update/Replace
* `PATCH`   Partial update
* `DELETE`  Remove content
* `HEAD`    Response header from `GET`
* `OPTIONS` Valid choices

There are other potential things here: <https://annevankesteren.nl/2007/10/http-methods>  
There is a list of approved methods baked into node <https://github.com/nodejs/node/blob/master/deps/http_parser/http_parser.h> These are the only accepted options. <http://expressjs.com/en/4x/api.html#app.METHOD>

Specs <https://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html>

##Data
This will mostly be textual.
JSON used to store data and metadata.

May also use schemas

Other media may also be stored. Constrained by server host machine.

## Tasks
### (Meta)Data
**Create a fragment**  
New fragment. Wait until save | blur. Don't want empty files.  
Current content -> Fragment ID

**Update a fragment**  
Make changes to an existing fragment  
All content | A diff -> Version number | Error if changed from elsewhere

**Delete a fragment**
Accept unless it is referenced elsewhere  
Modified version to willingly mess it up? Use `PURGE` instead

**Search fragments**
Search term | Regex? -> List of matches [{fragmentID: [matches]}]

**Get fragment**  
Option to specify the version  
and the components

**Recursively get fragments**  
As an option?  
Use this to fetch a structure in one go.  
*Risk of file fetching loop?*

**Places where fragment is used**

**Split a fragment**  
To avoid breaking for others, make the current fragment a link to two new fragments that contain the content.  
The person splitting can then remove any unneeded parts from their document.

**Set fragment accessibility**
Private | Public | List of people / groups

###Schema
**Create Schema**  
Schema -> Schema ID

**Get Schema**  
Schema ID -> Schema

**Search Schema**  
Search term | Regex? -> List of matches [{fragmentID: [matches]}]

###Author
**Add an author**  

**Get author info**  
AuthorID -> Author info (Includes list of composite fragments)

**Get author fragments**  
Paginated list of all fragments  
Support filters?

**Get author of fragment**  
FragmentID -> Author info (Includes the ID, avoids a second look up)