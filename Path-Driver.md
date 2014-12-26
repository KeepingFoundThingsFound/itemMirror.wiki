PathDriver.js is a set of utilities that helps with creating and modifying paths. Path driver does not rely on any external library, and can be used together with any type of storage that utilizes path names.

# Methods
The methods that path driver provides allow paths to be joined, split, formatted, and can detect whether or not a path is root. These are quite often used together to stitch new URIs for files.

# Future Work
Currently, the path separator is "/". It isn't possible to specify a different kind of separator, but it may be useful optionally specify a different one as a parameter to the methods.

Internally, path driver is just manipulating a string that represents a path. A better representation would be an ordered array of folders, that can then be stringified. This would allow for a variety of different paths, and be more flexible for extensions that are required for different paths.