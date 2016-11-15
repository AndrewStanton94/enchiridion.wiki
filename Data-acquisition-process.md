1. Get a fragment
    This would be a single entity
2. Determine data types
    E.g. Media / languages
    Also specify transclusion, parallels
3. Determine type to use
    User data on known languages  
    Other preferences  
    Detect browser capability
4. Fetch and use data processor
    Any processing of the content  
    This may decide the renderer to use
5. Fetch and use renderer
    Creates the elements to be placed on screen

**Consider**
How this will handle nested structures.  
Are callbacks enough, or should it use a worker  
Both options won't protect the order