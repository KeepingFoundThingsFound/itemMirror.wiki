Welcome to the itemMirror.
This wiki is geared towards a core team of developers working on code base for support of itemMirror objects, their methods and drivers to target various storing applications  such as Dropbox, OneDrive, Google Drive and Box.

If you have no idea what ItemMirror is and want a better understanding, take a look at the [FAQ](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/itemMirror-FAQ)
This wiki will deal with important issues concerning  the interplay between the 3 driver types -- itemDriver, xoomlDriver and syncDriver -- and their use to insure that:

1. a XooML2 fragment ("xooml2.xml"  file typically) accurately reflects the reality of the grouping item (very often but not necessarily a folder) that it is meant to "mirror".
2. the itemMirror object held by an itemMirror application for a giving grouping  item (e.g. "Folder A") is current with respect both to the "reality" of the grouping item ("Folder A") and its xooml2.xml fragment.

From this wiki will come guidelines for use of itemMirror objects (and their methods) by the developers of itemMirror applications.  These guidelines will eventually find themselves into a wiki in the "itemMirrorShowcaseApps" repository  (possibly to be renamed "itemMirrorApplications").

For more on the [itemMirror API](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html)

Before doing any sort of development on the ItemMirror library, take a look at the [setup](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/Setup), which details how to install the various libraries needed for core development of ItemMirror.

Currently, this wiki details why ItemMirror can be used in an application, a tutorial for how to use ItemMirror, as well as how each of the components work internally. The wiki will be extended and developed over time.