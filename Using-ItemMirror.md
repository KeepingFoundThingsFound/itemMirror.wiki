##Dropbox

Sign up for a dropbox API key by going to dropbox.com and creating an app
https://www.dropbox.com/developers/apps
Create it for the Dropbox API, not the Datastore API.

In order to test and develop, you want to have a localhost environment where you can host your ItemMirror application.

A couple popular solutions include:
* [Python's http server](https://docs.python.org/3.3/library/http.server.html) which is built into python:
* [Apache XAMPP](https://www.apachefriends.org/download.html) is an easy to set up variant that works on all platforms
* [Lighttpd](http://www.lighttpd.net/), a very fast, and much lighter alternative to Apache
* [Grunt-Connect](https://www.npmjs.org/package/grunt-connect) Often used in tandem with 'watch' and 'live-reload', it is a lightweight grunt plugin that is very similar in nature to Python's http server.

Back at the dropbox App Console, allow multiple users and type in a redirect URI.
As of OAuth 2, valid redirect URI can either be an https TLS secured web server, or "http://localhost:xxxx/yourfolder/yourapp.html" for your local development environment
If you have Windows 8, you can set apache to listen to port 80 and use "http://localhost/yourfolder/yourapp.html". If you're using Vista or 7,
then you will have to pick a different port and replace xxxx to match. If you plan to use URL rewriting, different ports, or both a server and localhost, you can add multiple redirect URIs.

In our code, ItemMirror extends the unofficial dropbox javascript API
https://github.com/dropbox/dropbox-js

To load it via CDN, include in your .html file

```html
<script src="//cdnjs.cloudflare.com/ajax/libs/dropbox.js/0.10.2/dropbox.min.js"></script>
```

If you are a core developer and want to reference documentation for this api, go to:
http://coffeedoc.info/github/dropbox/dropbox-js/master/classes/Dropbox/Client.html

If you are indeed using dropbox, declare the following variables

```javascript
var   dropboxClient,
      dropboxAuthDriver,
      dropboxXooMLUtility,
      dropboxItemUtility,
```

We'll be using the default Authentication Driver: [Redirect](https://github.com/dropbox/dropbox-js/blob/stable/guides/builtin_drivers.md#dropboxauthdriverredirect).
But others have been known to work, such as:
* [Popup](https://github.com/dropbox/dropbox-js/blob/stable/guides/builtin_drivers.md#dropboxauthdriverpopup)
* [Chrome Extension](https://github.com/dropbox/dropbox-js/blob/stable/guides/builtin_drivers.md#dropboxauthdriverchromeextension)

```javascript
//Browser-side applications do not use the API secret. 
dropboxAuthDriver = new Dropbox.Drivers.Redirect({
  rememberUser: true
});
dropboxClient = new Dropbox.Client({ key: "your-key-here" });
dropboxClient.authDriver(dropboxAuthDriver);
```

You will then prime the Objects to initiate an ItemMirror that will work with dropbox

```javascript
dropboxXooMLUtility = {
  driverURI: "DropboxXooMLUtility",
  dropboxClient: dropboxClient
};
dropboxItemUtility = {
  driverURI: "DropboxItemUtility",
  dropboxClient: dropboxClient
};
```

##ItemMirror

For full documentation of the API, clone the github repository and run `grunt document`. The documentation should be in the folder `documentation`, and any web browser will be able to display it.

For a Demo, visit: https://github.com/KeepingFoundThingsFound/itemMirrorDemo-Explorirror
There are 3 branches. Master (Simple), Beta (Supports Files with public links), and Cut-and-Paste-Demo which supports Create, copying, and moving Phantom Associations.

We'll be constructing our first ItemMirror using Case 3: Check if an ItemMirror object already exists, and if not, create a new one.
The value "groupingItemURI" will be your starting point. "/" is the root of the User's Dropbox. If you wanted a ItemMirror confined to a Directory named FolderName, then use "FolderName" 

```javascript
groupingItemURI = "/"
itemMirrorOptions = {
  groupingItemURI: groupingItemURI,
  xooMLDriver: dropboxXooMLUtility,
  itemDriver: dropboxItemUtility,
  readIfExists: true
};
```

### Creating the "Root" ItemMirror Object (after Service-Client Authentication)

```javascript
function run() {
    dropboxClient.authenticate(function (error, client) {
        if (error) {
            throw error;
        }
        constructNewItemMirror();
    });
}

function constructNewItemMirror(){

    new ItemMirror(itemMirrorOptions, function (error, itemMirror) {
        if (error) { throw error; }
        itemMirror.listAssociations(function (error, GUIDs){
            
            itemMirror.getAssociationDisplayText(GUIDs[i], function(error, text){
                //Do Stuff with it
            });
            createItemMirrorFromGroupingItem(itemMirror);
            //Create a new Item Mirror for each Associated Grouping Item
            itemMirror.createItemMirrorForAssociatedGroupingItem(GUID, function (error, newItemMirror) {
                if (error) { throw error; }
                //Do Stuff with your new ItemMirror
                itemMirror.getItemDescribed(function (error, itemDescribed) {
                    if (error) { throw error; }
                    alert("newItemMirror from Association displayText" + itemDescribed);
                });
            });
        });
    });
}
```

### Printing the Grouping and Non-Grouping Associations
Use jQuery to read and print data using ItemMirror Prototype functions such as:
- itemMirror.getDisplayText
- itemMirror.getAssociatedAssociation
- itemMirror.getLocalItem
- itemMirror.isAssociatedItemGrouping

### Adding and Deleting Associations

Create an object for the association you wish to create.
3 Cases are implemented, see documentation.

```javascript
createAssociationOptions = {
  1: {
    displayText: "case1"
  },
  2: {
    displayText: "case2",
    itemURI: "http://case2"
  },
  7: {
    displayText: "case7",
    itemName: "case7",
    isGroupingItem: true
  }
};
```

Then pass it into the createAssociation Method

```javascript
function createAssociation(itemMirror, options) {
  itemMirror.createAssociation(options, function (error, GUID) {
    if (error) {
      throw error;
    }

    //Do stuff with it
        
    getDisplayTextForAssociation(itemMirror, GUID);
    upgradeAssociation(itemMirror, GUID);
    deleteAssociation(itemMirror, GUID)
 });
}
```

Delete association also deletes physical files pertaining to an association.

Move, Copy, Cut, and Paste are now supported,

Clipboard Style
- [cutAssociation](http://keepingfoundthingsfound.github.io/itemMirrorWebClient/classes/ItemMirror.html#method_cutAssociation)
- [copyAssociation](http://keepingfoundthingsfound.github.io/itemMirrorWebClient/classes/ItemMirror.html#method_copyAssociation)
- [pasteAssociation](http://keepingfoundthingsfound.github.io/itemMirrorWebClient/classes/ItemMirror.html#method_pasteAssociation)

Direct Move and Copy Style
- [duplicateAssociation](http://keepingfoundthingsfound.github.io/itemMirrorWebClient/classes/ItemMirror.html#method_duplicateAssociation)
- [moveAssociation](http://keepingfoundthingsfound.github.io/itemMirrorWebClient/classes/ItemMirror.html#method_moveAssociation)

see Documentation for further details

### Using Namespace Elements (namespace URI, namespaceAttributes, and namespaceData)

There are two different ways namespace data can exist, either as a FragmentNamespace Element or an AssociationNamespace Element. 

The following is an example of an Association Namespace Element with no namespaceData set, only a namespace attribute set. 
`
<association associatedXooMLDriver="" associatedXooMLFragment="Itinerary/XooML2.xml" localItem="Itinerary" displayText="Itinerary" associatedItem="Itinerary" ID="dc0559e5-c797-4386-b803-5a505ecd68bc">

       <associationNamespaceData priority="1"/>

</association>
`
Notice how the tag/element is nested within the Association element. If it was a fragmentNamespace Element, it would be contained somewhere within the XooML fragment's <fragment></fragment>

namespaceURI has yet to be implemented, once it is, you can see another attribute similar to 'namespaceURI="itemMirrorApplication.com"'

Adding in adding in namespaceData would result in the creation of a non-self-closing tag. <associationNameSpacedata> [YOUR DATA HERE] </associationNamespaceData> where in you can nest your own XML tags or enter XML literals.

**Set the namespaceURI**
Everytime you wish to work with namespace attributes, you'll need to create a URI that's probably unique to your application. A good way of doing this is to use a URL address that is for that application. 

**Check if exists**
[hasAssociationNamespace](http://keepingfoundthingsfound.github.io/itemMirrorWebClient/classes/ItemMirror.html#method_hasAssociationNamespace)
[hasFragmentNamespace](http://keepingfoundthingsfound.github.io/itemMirrorWebClient/classes/ItemMirror.html#method_hasFragmentNamespace)

**List Attributes** 
[listAssociationNamespaceAttributes](http://keepingfoundthingsfound.github.io/itemMirrorWebClient/classes/ItemMirror.html#method_listAssociationNamespaceAttributes)
[listFragmentNamespaceAttributes](http://keepingfoundthingsfound.github.io/itemMirrorWebClient/classes/ItemMirror.html#method_listAssociationNamespaceAttributes)

**Get value from Attribute**
[getFragmentNamespaceAttribute](http://keepingfoundthingsfound.github.io/itemMirrorWebClient/classes/ItemMirror.html#method_getFragmentNamespaceAttribute)
[getAssociationNamespaceAttribute](http://keepingfoundthingsfound.github.io/itemMirrorWebClient/classes/ItemMirror.html#method_getAssociationNamespaceAttribute)

**Get Namespace Data (Nested Content)**
[getAssociationNamespaceData](http://keepingfoundthingsfound.github.io/itemMirrorWebClient/classes/ItemMirror.html#method_getAssociationNamespaceData)
[getFragmentNamespaceData](http://keepingfoundthingsfound.github.io/itemMirrorWebClient/classes/ItemMirror.html#method_getFragmentNamespaceData)

**Set**
[setAssociationNamespaceAttribute](http://keepingfoundthingsfound.github.io/itemMirrorWebClient/classes/ItemMirror.html#method_setAssociationNamespaceAttribute)
[setAssociationNamespaceData](http://keepingfoundthingsfound.github.io/itemMirrorWebClient/classes/ItemMirror.html#method_setAssociationNamespaceData)
[setFragmentNamespaceAttribute](http://keepingfoundthingsfound.github.io/itemMirrorWebClient/classes/ItemMirror.html#method_setFragmentNamespaceAttribute)
[setFragmentNamespaceData](http://keepingfoundthingsfound.github.io/itemMirrorWebClient/classes/ItemMirror.html#method_setFragmentNamespaceData)

**Delete**
[removeAssociationNamespaceAttribute](http://keepingfoundthingsfound.github.io/itemMirrorWebClient/classes/ItemMirror.html#method_removeAssociationNamespaceAttribute)
[removeFragmentNamespaceAttribute](http://keepingfoundthingsfound.github.io/itemMirrorWebClient/classes/ItemMirror.html#method_removeFragmentNamespaceAttribute)
Namespace data can be set to "" blank or its content can be read, selectively removed, and then set.
Although attributes can be removed. There is currently no way to remove namespace elements without removing the XooMLfragment or removing the file or folder it's associated with.