The XooML driver is a set of utilities for manipulating XooML fragments with javascript. Item Mirror uses the XooML driver for two main purposes.

# Reading and Writing XooML fragments

The XooML fragments need to be saved and loaded from some type of storage platform. The driver is used for the actual writing of the XML file and reading it. Currently, Dropbox and Google Drive are the only supported storage platforms. In many cases the reading and writing functionality that's provided by the XooML Driver is the same as what's provided for the corresponding Item Driver, however there are cases when there could be differences between these.

# Editing XooML fragments

XooML has a very specific schema, and it's important to respect that schema and manipulate the XML so that it retains its structure. XooML driver provides javascript methods that allow one to directly manipulate the edited XML without the worry of breaking the structure. It treats it parses the XML and creates a javascript object that can be manipulated by developers. These methods are then exposed to Item Mirror and used for editing the associations and metadata of fragments. The specifics for dealing with the internal XMl structure are actually delegated to the FragmentEditor.