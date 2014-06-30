#The Drivers:
ItemMirror is built up from several components known as drivers. These drivers provide various functionality to the main library, and a level of organization that makes it easier to develop. All of these can be found in the [scripts directory](https://github.com/KeepingFoundThingsFound/itemMirrorWebClient/tree/master/scripts).

##[ItemMirror.js](https://github.com/KeepingFoundThingsFound/itemMirrorWebClient/blob/master/scripts/ItemMirror.js)
The main file. It loads all of the drivers as dependencies.
It relies mainly on prototypal methods that access its hidden classes (prepended with underscore) and have methods that build off its various drivers.

##[FragmentDriver.js](https://github.com/KeepingFoundThingsFound/itemMirrorWebClient/blob/master/scripts/FragmentDriver.js)
Driver that handles writing to and reading from the XooML fragment. 
This should probably be integrated into XooMLDriver.js

##[ItemDriver.js](https://github.com/KeepingFoundThingsFound/itemMirrorWebClient/blob/master/scripts/ItemDriver.js)
Driver that handles writing to and reading from the Data Storage Space.

##[PathDriver.js](https://github.com/KeepingFoundThingsFound/itemMirrorWebClient/blob/master/scripts/PathDriver.js)
Provides functions for routing to paths in the Data Storage Space
[This should eventualy be integrated into the itemDriver]

##[SyncDriver.js](https://github.com/KeepingFoundThingsFound/itemMirrorWebClient/blob/master/scripts/SyncDriver.js)
Provides functions for syncing between Storage space and XooML

##[XooMLDriver.js](https://github.com/KeepingFoundThingsFound/itemMirrorWebClient/blob/master/scripts/XooMLDriver.js)
Driver that manages where the XooMLFragment is kept.

##[XooMLUtil.js](https://github.com/KeepingFoundThingsFound/itemMirrorWebClient/blob/master/scripts/XooMLUtil.js)

##[XooMLConfig.js](https://github.com/KeepingFoundThingsFound/itemMirrorWebClient/blob/master/scripts/XooMLConfig.js)

##[XooMLExceptions.js](https://github.com/KeepingFoundThingsFound/itemMirrorWebClient/blob/master/scripts/XooMLExceptions.js)