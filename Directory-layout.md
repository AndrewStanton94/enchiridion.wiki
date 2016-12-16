This project follows the file structure from the Express generator.

* bin
    A file to start the project
* routes
    The handlers for RESTful paths
* src
    Contains the source code and styling
    + js The source of the application. Gets concatenated and served from public
    + lib External libraries
    + node Non-route code for the node server
    + plugins The self-contained units to handle processing and rendering of fragments
    + style CSS separation of layout (needed) and aesthetics (optional, can be removed without breaking the app)
* t
    Test files
* views
    The ejs templates

* public
Directory to store processed code and user data