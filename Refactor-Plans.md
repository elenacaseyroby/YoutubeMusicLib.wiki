# General

* move models.py into separate class files with their respective functions (soon to be methods)

* Finish reviewing code with Flake8

* Refactor JS 

* Try to make as much of the website load without database connection as possible
* Clean up run.py, config.py, requirements.txt, etc

* Secure db vulnerabilities
* Add migrations

* Refactor user auth

# Done

* Delete unused code or put into a feature branch if plan to use it later.  Ex. viewsClass 
* A module should be a unit of source code that is self-contained.  If a change in one module affects another, the two modules are coupled. Move coupled modules into the same file so that changing modules in one file does not affect any modules outside that file.  Sort into files like Playlist, Artist, etc. 
* Employ rest:
    * instead of /getvideos as a resource -> /videos should be your resource and your request verb should be GET.  Gan do this for all resources (trends, listens, genres, etc)

