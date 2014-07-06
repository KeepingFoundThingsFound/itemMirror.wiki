PathDriver.js is a set of utilities that helps with creating and modifying paths. Path driver does not rely on any external library, and can be used together with any type of storage that utilizes path names.

# Methods
The methods that path driver provides allow paths to be joined, split, formatted, and can detect whether or not a path is root. These are quite often used together to stitch new URIs for files.

# Future Work
Currently, the path separator is "/". It isn't possible to specify a different kind of separator, but it may be useful optionally specify a different one as a parameter to the methods.