# Application Development Tutorial

## Table of Contents
- [Introduction to iM](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/App-Development-Tutorial#intro)
  - [Setup](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/App-Development-Tutorial#setup)
  - [Dependencies](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/App-Development-Tutorial#dependencies)
  - [Initializing Cloud Stores](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/App-Development-Tutorial#initCloudStores)
- [Lesson One: Your First iM Object](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/App-Development-Tutorial#lesson1)
  - [Constructing the Root itemMirror Object](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/App-Development-Tutorial#constructingRoot)
  - [Displaying Associations on Page](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/App-Development-Tutorial#displayingAssociations)
  - [Sorting Associations into Grouping and Non-Grouping Items](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/App-Development-Tutorial#sortingAssociations)
- **[Exercise One: Your First iM Object](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/App-Development-Tutorial#exercise1)**
- [Lesson Two: Navigation and Metadata](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/App-Development-Tutorial#lesson2)
  - [Navigation](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/App-Development-Tutorial#navigation)
    - [Traveling Down into an Association](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/App-Development-Tutorial#travelDown)
    - [Back Button](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/App-Development-Tutorial#backButton)
  - [Namespace Attributes](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/App-Development-Tutorial#namespaceAttributes)
- **[Exercise Two: Navigation](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/App-Development-Tutorial#exercise2)**
- [Lesson Three: Persistence of Metadata](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/App-Development-Tutorial#lesson3)
- **[Exercise Three: Persistence of Metadata](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/App-Development-Tutorial#exercise3)**
- [Lesson Four: Save & Refresh](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/App-Development-Tutorial#lesson4)
- **[Exercise Four: Save & Refresh](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/App-Development-Tutorial#exercise4)**

**itemMirror API can be found [HERE](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html)**


***

## <a name="intro">Introduction</a>

***

## <a name='setup'>Setup</a>

There are just a few things we need to take care of before we can actually start creating our application. In this section we will go over exactly what needs to be in place before the first lines of code actually get written.

### <a name='dependencies'>Dependencies</a>

In order for itemMirror to run properly, you need to ensure you have the proper libraries installed:

- item-mirror.js
  - Found right here at [https://github.com/KeepingFoundThingsFound/itemMirror/tree/decouple-drivers](https://github.com/KeepingFoundThingsFound/itemMirror/tree/decouple-drivers). However we will be using the "decouple-drivers" branch, so make sure to clone that branch. This can be done directly by using the command :
```
git clone -b decouple-drivers https://github.com/KeepingFoundThingsFound/itemMirror.git
```
- The official Dropbox Library, dropbox.js
  - Found at [https://github.com/lavelle/dropbox](https://github.com/lavelle/dropbox)
- A link to Google Drive Client Library, client.js
  - Found at [https://apis.google.com/js/client.js](https://apis.google.com/js/client.js)

###<a name='initCloudStores'>Initializing Cloud Stores</a>

Before diving into actually creating an itemMirror application, it's important to create an application profile in the app consoles of any stores we want to use. This will supply us with any app keys we might need in order for our application to safely connect to each store through their api.

#### Dropbox

<img src="http://i.imgur.com/8TGFLXo.png" alt="Dropbox App Console" width="600px" />

**Setting Up Dropbox App**

1. Create an app on the Dropbox API with full dropbox permissions on your [App Console](https://www.dropbox.com/developers/apps/create)
2. Allow for users other than yourself to connect to their Dropbox through your app by pressing the "Enable Additional Users" button to the right of "Development Users". At first, this only allows 100 different individuals to connect to your app - but this can be expanded later by applying for production.
3. Take note of your 15-character app and secret keys, these will be needed to authorize your app in your code.
4. Put the full URL of wherever you're going to put your oAuth Receiver code.

**If you haven't authorized Dropbox with oAuth before, [here's an example of how to do so](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/Connecting-Your-App-to-Dropbox)**

**Common Dropbox Issues**

Invalid URL:


***

#### Google Drive

***

## <a name='lesson1'>Lesson One: Your First iM Object</a>

### Rendering an itemMirror Object on a Web Site

To use itemMirror, you will first construct an iM object for the root folder of your cloud store. The iM object mirrors the structure of the folder, and lets you view the contents of the folder indirectly. In this section, you will:

1. Construct the root iM object
2. Show all of the associations of the root iM object on the page
3. Sort the associations into grouping items and non-grouping items

***

**<a name='constructingRoot'>Constructing an itemMirror Object for the Root Folder</a>**

The root itemMirror object is extremely important, as it is the launching point of the iM application. The user will be able to navigate to other iM representations of their cloud store from this initial iM object. It's generally a good idea to save this object as a global variable, as it will most likely be needed throughout the entire application. To initialize this root, we will be using the [itemMirror constructor](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html). Note that there will currently be discrepancies between the API and the version we will be using, as it is under construction.

This root is constructed by creating an New ItemMirror(store, callback) where store is a string of either "Dropbox" or "Google Drive" depending on which cloud service you're using.

Here's an example of using the constructor :

```js
// When creating the ItemMirror object, the first argument is a string specifying the cloud store you're using
// and the second argument is the callback function which will be executed after that iM object is created
var store = "Dropbox";
var im = new ItemMirror(store, function(error, newMirror) {
    if(error) {
        console.log(error);
    } else {
        // Set the global variable to the new itemMirror object
        im = newMirror;
        console.log("Initial Return = " + im)
        
        // At the moment, creating the root iM object returns an object with two associations
        // that correspond to the two supported stores. In the future this will be all done within
        // the itemMirror code, but for now we need to add this extra step.
        associations = im.listAssociations();
        store = "Dropbox";
        for(var i =0; i < associations.length; i++) {
            var displayText = im.getAssociationDisplayText(associations[i]);
            if(displayText == store) {
            	im.createItemMirrorForAssociatedGroupingItem(im.associations[i], function(error, newMirror) {
                   if(!error){ 
                       im = newMirror;
                       console.log("Root Folder = " + im);

                       // Logic to display or refresh view...

                   } else {
                       console.log(error);
                   }
                });
            }
        }
    }
});

```

***

**<a name='displayingAssociations'>Displaying Associations on Page</a>**

This newly constructed itemMirror contains associations representing all of the files and folders on your chosen root level of your cloud store. Now all that needs to be done is to use this information to display the information accordingly on your page. To do this, we're going to use the [listAssociations](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html#method_listAssociations) and [getAssociationDisplayText](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html#method_getAssociationDisplayText) methods.
The listAssociations method returns an array of GUIDs (Globally Unique IDs if you've forgotton), one for each association at the current level of your cloud store. The getAssociationDisplayText method  is passed in a GUID, and returns that item's "DisplayText". This DisplayText originally is what the name of the association is in the cloud store, but can be changed to fit any of your application's needs (i.e. in-place editing, visited later) by calling the [setAssociationDisplayText](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html#method_setAssociationDisplayText) method. This DisplayText persists from session to session and is saved in the XooML.

In our example, we're going to display our associations as simple divs on the page:

```
// Save the array of guids into its own variable (usually global)
var associations = im.listAssociations;
var displayArea = $("#displayArea");
printAssociations(associations, displayArea);

// Loops through each of the associations in the iM object, and appends them onto the given jQuery object
function printAssociations(associationList, appendingElement) {
    // Loop through each association
    for(var i = 0; i < associationList.length; i++) {
        var guid = associationList[i];
        var displayText = im.getAssociationDisplayText(guid);
        var html = "<div im-guid='" + guid + "' class='association>'
                       <p>" + displayText + "</p>
                    </div>";
        appendingElement.append(html);
    }
}
```

Now each association is displayed one after the other after the element with the id of 'displayArea'.

***

**<a name='sortingAssociations'>Sorting Associations into Grouping and Non-Grouping Items</a>**

While having a basic view of each association is important - it's equally important for the user to be able to distinguish the difference between a grouping item that "contains" other elements (such as a folder), and a non grouping item (such as a file). Fortunately, itemMirror's [isAssociationAssociatedItemGrouping method](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html#method_isAssociationAssociatedItemGrouping) can be called to determine if an association is a grouping item. This method returns "true" in the case the the association is a grouping item, and false otherwise.

By using this method, we can slightly tweak our existing code in order to separate the associations into grouping items and non-grouping items:

```js
// Save the array of guids into its own variable (usually global)
var associations = im.listAssociations;
// Initializes empty arrays for each type of association
var groupingItems = [];
var nonGroupingItems = [];

// Loops through all the associations and pushes them into their correct arrays
for(var i = 0; i < associations.length; i++) {
    if(im.isAssociationAssociatedItemGrouping(associations[i])) {
        groupingItems.push(associations[i]);
    } else {
        nonGroupingItems.push(associations[i]);
    }
}

var nonGroupingDisplayArea = $("#nonGroupingDisplayArea");
var groupingDisplayArea = $("#groupingDisplayArea");

// Prints out associations
printAssociations(groupingItems, groupingDisplayArea);
printAssociations(nonGroupingItems, nonGroupingDisplayArea);

// Loops through each of the associations in the iM object, and appends them onto the given jQuery object
function printAssociations(associationList, appendingElement) {
    // Loop through each association
    for(var i = 0; i < associationList.length; i++) {
        var guid = associationList[i];
        var displayText = im.getAssociationDisplayText(guid);
        var html = "<div im-guid='" + guid + "' class='association>'
                       <p>" + displayText + "</p>
                    </div>";
        appendingElement.append(html);
    }
}
```

Now instead of one jumble of grouping and non-grouping items, both types of associations are appended to a different element depending on if they are a grouping item or not.

***

### <a name='exercise1' >Exercise One: Your First iM Object </a>

1. [Start a session with Dropbox](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/App-Development-Tutorial#initCloudStores) (with root-level access)
2. [Create an iM object](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/App-Development-Tutorial#constructingRoot) for the root folder
3. With reference to this object, display a simple list of all subfolders for the root folder. Note that this involves the following methods 
  - listAssociations to get list of GUIDs, one per association. 
  - For each GUID in the list:
    - [isAssociationAssociatedItemGrouping (GUID)](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html#method_isAssociationAssociatedItemGrouping)
    - If TRUE then display [getAssociationLocalItem (GUID)](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html#method_getAssociationLocalItem)
  - Look at the display, compare with separate listing (in file manager or Dropbox) of contents of the root folder, and verify:
    - Each line represents a subfolder for the root folder.
    - Each subfolder in the root folder is represented by a line the display you have generated.
  - Speculate: why is the method called “isAssociationAssociatedItemGrouping”?
    - What do you think “Association” means?
    - What about “AssociatedItem”?
    - What does it mean to be “Grouping”?
4. Variations:
  - For each GUID in the list:
    - isAssociationAssociatedItemGrouping (GUID)
    - but now, if FALSE then display getAssociationLocalItem (GUID)
  - Compare display with separate listing of contents of the root folder and verify:
    - Each line now represents a file (not subfolder) of the root folder
    - Conversely, each file in the root folder is represented by a line in the display.
  - Instead of displaying getAssociationLocalItem, display instead the results of [getAssociationDisplayText (GUID)](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html#method_getAssociationDisplayText). Try both for associations for which “Grouping” is TRUE and for which “Grouping” is false.
    - How do these displays compare with those generated using “getAssociationLocalItem”?
    - Is there ever a time when displayText and localItem for the same association might have different values?
5. Try all of the above only now through a session with Google Drive rather than Dropbox.

***

## <a name='lesson2'>Lesson Two: Navigation and Metadata</a>

### <a name='navigation'>Navigation</a>

<a name='travelDown'>**Traveling Down into an Association**</a>

Undoubtedly in your application there is going to be a point where you need to "travel down the rabbit hole" and display a new itemMirror association. Fortunately, it's quite simple to do this! We will be using the [createItemMirrorForAssociatedGroupingItem method](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html#method_createItemMirrorForAssociatedGroupingItem) to create a new itemMirror object to "travel to". 

This method takes as an argument the ID (a GUID) of the association in the iM object that has as an associatedItem (and localItem) the name of a subfolder for which you want to create a new itemMirror object. If there is no localITem or this does not represent a subfolder, then the method will return an error. Check to be sure if you want by first invoking the isAssociationAssociatedItemGrouping method (with the same GUID as the ID).

Once this new iM object has been created, your app can update the current display to show the contents of this new iM object (just as you did for the root iM object).

An example of a function that navigates to a new mirror might look something like this:

```js
function navigateMirror(guid) {
    // Create a new a itemMirror from a grouping item of the current one 
    im.createItemMirrorForAssociatedGroupingItem(guid, function(error, newMirror) {
	if(!error) {
            // If there are no errors, set the current itemMirror to the newly-created one
	    im = newMirror;

            // Then, add logic to update your page's state to reflect this change           

        } else {
            console.log(error);
        }
    });
}
```

As you can see, it really is quite simple to navigate into an associated grouping item!

<a name='backButton'>**Traveling to a Parent itemMirror Object (i.e. "Back Button")**</a>

Once you've traveled down the folder hierarchy, it's important to also allow the user to travel back up through the itemMirror objects. Fortunately, each itemMirror object that is created stores its creator (except for the root object which stores "null"). This object can be accessed via the [getCreator Method](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html#method_getCreator). Note that this isn't it's "parent" per-say, as multiple itemMirrors can possibly link to the same one.

A simple way of implementing a back navigation button is to get the current iM object's creator, set the global iM variable to the returned "previous" iM object, then refreshing the page's view accordingly.

```js

function navigatePrevious() {
    var previous = im.getCreator();

    // Check to see if there is a creator object
    if(previous) {
        im = previous;
        
        //Refresh iM display        

    }
}

```

### <a name='namespaceAttributes'>Namespace Attributes</a>

Namespace attributes are ways in which data can persist on the associations and fragment levels within and even __between__ multiple applications. As this information is stored in the XML, this information is specific to the itemMirror object and can be accessed regardless of which application builds the iM.

The relevant methods are :

- Fragment-Level
  - [addFragmentNamespaceAttribute](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html#method_addFragmentNamespaceAttribute)
  - [setFragmentNamespaceAttribute](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html#method_setFragmentNamespaceAttribute)
  - [getFragmentNamespaceAttribute](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html#method_getFragmentNamespaceAttribute)
  - [removeFragmentNamespaceAttribute](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html#method_removeFragmentNamespaceAttribute)
  - [listFragmentNamespaceAttributes](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html#method_listFragmentNamespaceAttributes)
- Association-Level
  - [addAssociationNamespaceAttribute](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html#method_addAssociationNamespaceAttribute)
  - [getAssociationNamespaceAttribute](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html#method_getAssociationNamespaceAttribute)
  - [setAssociationNamespaceAttribute](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html#method_setAssociationNamespaceAttribute)
  - [removeAssociationNamespaceAttribute](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html#method_removeAssociationNamespaceAttribute)
  - [listAssociationNamespaceAttributes](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html#method_listAssociationNamespaceAttributes)

Here's a simple example of how a namespace attribute might be created, changed, and deleted:

```js
// MyTrip

var imDayOne; //Assume this is already set to the current iM fragment, representing a day on a vacation

// Adding a namespace attribute with the variable name "Hotel" to the "MyTrip" namespace
imDayOne.addFragmentNamespaceAttribute("Hotel", "MyTrip");

// Setting that namespace to a hotel
imDayOne.setFragmentNamespaceAttribute("Hotel", "Four Seasons", "MyTrip");

// Getting the information just set
console.log("On day one, we're going to stay at " + imDayOne.getFragmentNamespaceAttribute("Hotel", "MyTrip"));

// Deciding to sleep in their car, the person no longer needs to keep track of their daily hotel
imDayOne.removeFragmentNamespaceAttribute("Hotel", "MyTrip");


```

In the above example, had the "Hotel" namespace attribute not been removed, any application could've accessed which hotel was associated with that iM object in the "MyTrip" namespace.

***

### <a name='exercise2' >Exercise Two: Navigation </a>

1. Create a function, orderSubfoldersByName that, given an iM object, does the following:
  - _listAssociations_ to get an array of IDs (GUIDS) for the iM object.
  - Create a new array of IDs representing only those associations that represent grouping items (subfolders). __Question:__ _Which method will you need to use to test if an association represents a subfolder or other grouping item?_
  - Order this new array alphabetically with respect to an association’s _displayText_.
  - Return the array.
2. Invoke the order function with the root-level iM object — call it iM(r) — as an argument.
3. Create a new iM object, call it iM(1) using the iM(r) association specified by the first element in the returned array.  Display this object. (You decide how).
4. Put a “Back” button in your interface so that user can go back to a display of the previous iM object, iM(r). __Question:__ _Which method will you need to use in order to go back?_

***

## <a name='lesson3'>Lesson Three: Persistence of Metadata</a>

From Lesson One you learned how to create an initial iM object representing the root-level  folder of a store (in Dropbox or Google Drive). From Lesson Two you learned how to create and display additional iM objects so that  your user can travel up and down the hierarchy rooted by the initial iM object. In this Lesson Three  you will learn how to use metadata (as namespace attributes stored both at the fragment level and the level of an association) in order to do many useful things including  preserving state between sessions and “trails” for where the user has been.

Objectives: 
1. Lean to Add and Set namespace attributes both at the “fragment-level” (for the iM object overall and the folder it represents) and at the level of an association (e.g., representing a subfolder or file).
2. Know when to use fragment vs. association level attributes.
3. Combine what you’ve learned so far to support two features that may be useful in your app (see below)

Key Methods:
- [addFragmentNamespaceAttribute](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html#method_addFragmentNamespaceAttribute)
- [setAssociationNamespaceAttribute](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html#method_setAssociationNamespaceAttribute)
- [setFragmentNamespaceAttribute](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html#method_setFragmentNamespaceAttribute)
- [getAssociationNamespaceAttribute](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html#method_getAssociationNamespaceAttribute)
- [getFragmentNamespaceAttribute](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html#method_getFragmentNamespaceAttribute)

### <a name='exercise3' >Exercise Three: Persistence of Metadata </a>

Code for the steps below and then explain or, even better, illustrate in running code, how the work you have done can be used to support the following “Now, where was I?” features:

1. Same Folder Feature: The ability in a new app session, to return immediately to the folder last in view when the app was last used (in a previous session). 
2. Breadcrumbs Feature: For any folder currently in view (as represented by an iM object), give a different color (e.g., blue rather than black) to the displayText for associations representing subfolders if these associations have been “travelled” previously within your app to view subfolder contents. This is analogous to a web browser’s feature of coloring of links on a web page if you have clicked on these links previously. 

Steps:

1. Construct an itemMirror object for the root folder of a cloud store (either Dropbox or Google Drive).  Assign it to variaable iMr (or call it something else if you want).
2. Invoke .addFragmentNamespaceAttribute  for this iM object with attributeName = “currentFolder” (or name the attribute something else if you prefer).
3. Add a method to iMr named “saveCurrentFolder” (or name it something else if you prefer). This method should:
  - Accept an address for the folder represented by the iM object currently in view. Hint: this would be the groupingItemURI provided as an argument  when constructing this iM object.
  - Assign this value to the currentFolder (or whatever name you used) namespace attribute that you created for iMr using the method setFragmentNamespaceAttribute.

  - Note: Should your app have to keep track of this groupingItemURI? We don’t think so. By May 1st, we hope to have a session-specific attribute, itemDescribed, for each iM object created. Once  supported, you app can query any of the iM objects you have constructed for the value of itemDescribed which will provide a fully qualified path that can later be supplied to the constructor (as the value of groupingItemURI) to re-construct this object later.  Once supported savceCurrentFolder might change slightly to:

    - accept an iM object as an argument.
    - get the address for this iM object (to be  used later with the iM object constructor), using its itemDescribed attribute. 

4. Now create a function called “markAssociationAsTraveled” (or whatever) that takes as arguments an iM object and the ID for an association of this object. The function should invoke the following method for the iM object:
  - setAssociationNamespaceAttribute with the following arguments: 
    - “associaitonTraveled” for attributeName,
    - 1 for attributeValue,	
    - The association ID for GUID, 
    - Any old strong or your favorite Web address for URI.

Questions:
Overall describe or, better, illustrate in the running code of your app how you would use the work done in steps above to realize the two features above (1. Same Folder & 2. Breadcrumbs).  Hint: Steps 1 thru 3 relate to the Same Folder feature and sept 4 to the Breadcrumbs feature. As you address this larger question (in words or code), consider these more specific questions:

1. In Steps 1 thru 3, 
  - How is the namespace attribute currentFolder later used to realize the Same Folder feature? 
  - When must saveCurrentFolder be invoked (on iMr )  in order to realize the Same Folder feature? Could your app just wait until the end of the session to invoke this method? 
  - When working with a namespace attribute for “currentFolder” why not work with an association (e.g., a specific association of the iMr object for the root folder) rather than working at the “fragment” level (i.e., for the whole iM object and the folder it represents. 
  - Why work with an iM object (i.e., iMr) for the root folder? Why not with another object representing another folder?
  - Would it make sense to use the JavaScript prototype property to add saveCurrentFolder, dynamically, to the itemMirror class (for your application, of course, not for everyone)? Why or why not?
2. For step 4, 
  - How would the association namespace attribute associaitonTraveled later be used in support of the Breadcrumbs feature?
  - What if an association doesn’t have this namespace attribute? Should your app include a test for this (and then use default e.g., black color for the association’s displayText if associaitonTraveled isn’t in the association’s set of namespace attributes?
  - Instructions said to use “any old” URL as the value of the URI for your app’s namespace. Under what circumstances might it begin to matter?
  - The function markAssociationAsTraveled issues a setAssociationNamespaceAttribute method on the iM object specified in the argument without first doing invoking the  addAssociationNamespaceAttribute  — counting on the current behavior that an attribute specified by name in a set method is automatically created if it doesn’t already exist. Is this a good thing? Why or why not?
  - Is there another, better way to realize the effect of markAssociationAsTraveled ? How might you use the JavaScript prototype property?

***

## <a name='lesson4' >Lesson Four: Save & Refresh</a>

In lesson three, your app was able to create as well navigate through information. Specifically, your app  added new namespace attributes both at the fragment level (i.e., to describe the iM object overall and the folder it represents) and at the level of individual associations (i.e., to describe the file or subfolder represented by the association).

Almost half of all the methods that you can invoke for an iM object will result in some change to that iMobject. (See for yourself: Look in the API, [http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html), or look at “itemMirror methods, quick reference” in the share, “Cool web apps, spring 2016, shared” under “resources”.) Methods that change the iM object include all the “set” methods and all methods that “add”, “create”, “rename”, “move” or “delete”. 

The rub here is that though you can use these methods to change the iM object, changes don’t persist until you invoke the _.save_ method on this object. Furthermore, there is some chance that _.save_ will fail. 

What?? Why would save fail? When you save a local file (e.g., a document or a spreadsheet) you don’t expect “save” to fail (other than under unusual circumstances). Why would .save fail?

The short answer is that you are working in an open, web-wide world  where the folder F mirrored by the  iM object, _iM_,  in your app can change  “right out from under you” so to speak through the actions of another app from another computer or device or even from another app on the computer that runs your app. The app might be a desktop app such as a file manager (e.g., Windows Explorer or the Finder) or a word processor. The app might be web-based. The app could, in fact, even be another instance of your app! (e.g., as running in another browser window or tab).

A longer answer takes us through the steps that are followed with a _.save_:

1. Compare the value of the _GUIDGeneratedOnLastWrite_ attribute of the iM object to its counterpart as read from the xooml2.xml file (in the folder F that is being mirrored by the iM object). 
2. If these values match then .save succeeds and the following happens:
  - A new GUID is generated and the GUIDGeneratedOnLastWrite attribute in the iM object is set to this value
  - Information in the iM object is serialized into XML
  - Using the specified xoomlDriver, this XML replaces, entirely, the content of the xooml2.xml file.
3. What if values don’t match? Then _.save_ fails. The only thing for your app  to do in this case is to invoke a _.refresh_ which does the following:
  - Retrieve the contents of the xooml2 representation for _F_. And use these to create a new version of _iM_ (this is done through the specified xoomlDriver for the _iM_ object).
  - Retrieve a listing of the current contents for folder F. (This is done through the specified itemDriver for the _iM_ object).
  - Compare the contents retrieved for folder _F_ with those (esp. associations) in the new _iM_ object. (This is done through the specified syncDriver for the _iM_ object). In cases of conflict, resolve in favor of the reality of contents for folder _F_. For example, if a file or subfolder is listed for folder _F_ that is not represented by an association in _iM_ then add a new association (with a new GUID id) to the iM object. If a real association (for file or subfolder) is in _iM_ but not listed as a subfolder or file for folder _F_, then remove this association from the new _iM_ object.
  - Assign a new GUID as value to _iM’s_ attribute, GUIDGeneratedOnLastWrite. 
  - This new version of _iM_ reflects the latest in contents of the xooml2.xml file and the current reality of folder F. Serialize this object into XML and save this XML back into the xooml2.xml file. (This is done using the xoomlDriver specified for the _iM_ object).
  - Note that any changes made to _iM_ since the last successful save are lost. However, if the methods through which these changes were made have been buffered, then changes can be re-introduced to the new _iM_.
  - Now the _.save_ can be attempted again. And this attempt is likely to succeed if attempted immediately after _.refresh_ and the re-application of changes made since the last successful save.

Steps above realize an example of what is called optimistic concurrency control (OCC, [https://en.wikipedia.org/wiki/Optimistic_concurrency_control](https://en.wikipedia.org/wiki/Optimistic_concurrency_control)). “Optimistic” because we assume that the chances that .save fails are small. The number of users working in a shared space (with shared folders) is usually only a handful (e.g., friends, members of a team or members of  a family). And the chances that two users are working on the same folder at the exact same time are small. Contrast this with a world of on-line commerce (e.g., Amazon or Expedia) where thousands or even millions of transactions may take place in a few seconds and there is a need for more central database mechanisms of locking.

Even though we are “optimistic”, we have accept that _.save_ can sometimes fail. What to do? Two things:

  - Invoke _.save_ more frequently — possibly after each use of a method that changes the iM object. This may make your app slower but probably not by much. Experiment to see.
  - Between invocations of _.save_, be sure to buffer the sequence of methods involving changes to the iM object. That way, should _.save_ fail, your app can invoke a _.refresh_ (to issue a new GUID), re-apply changes, and then try _.save_ again. 99.999% of the time this should work.

#### Objectives:

1. Use _.save_ to persist changes in an iM object (back into the corresponding xooml2.xml file). 
2. Try working with iM objects for the same folder _F_ from two different instances of your app. If one app instance invokes _.save_ or _.refresh_ on one of the iM objects verify that an attempted _.save_ will fail on the other iM object.
3. Use _.refresh_ on this second iM object, reapply changes and then verify that _.save_ succeeds.

#### Key Methods:

- _save_
- _refresh_

***

### <a name='exercise4' >Exercise Four: Save and Refresh </a>

####Steps :

1. Construct an itemMirror object for the root folder of a cloud store (either Dropbox or Google Drive). Assign it to the variable _iM1_.
2. Invoke _.getDisplayName_ for this iM object and note the string returned.
3. Invoke _.setDisplayName_ to give this object a new display name, "Nice display name that has nothing to do with the folder name that this object formerly had by default".
4. Invoke _.save_. This should succeed. (But let us know if it doesn't).
5. Launch another instance of your app and, from this instance, construct a second iM object, assigned to iM2, for the same root folder.
6. Invoke _.getDisplayName_ for _iM2_ and verify that the  string returned is the string you assigned  when doing a _.setDisplayName_ on _iM1_ (i.e., the value returned should be “Nice display name  that  has nothing to do with the folder name that this object formerly had by default”.)
7. Now go back to the first instance of your app and invoke _.setDisplayName_ again on _iM1_ to give the displayName a value of "foo bar".
8. Invoke _.save_. This should fail! (Why?)
9. Now invoke _.refresh_.
10. Invoke _.getDisplayName._ What value is returned? (Hint: This should be the value, “Nice display name that  has nothing to do with the folder name that this object formerly had by default”).
11. Now invoke _.setDisplayName_ again on iM1 to give the displayName a value of “foo bar”.
12. Then, try _.save_ again. This should succeed now. (Why?).
13. Go back to the second instance of your app and issue _.getDisplayName._ What value is returned? (Hint: this should be the older value).
14. Now invoke _.refresh_ on iM2
15. Then invoke _.getDisplayName_. What value is returned? (Hint: this should be the new value!).

#### Questions:

Reflect upon what you have learned through this exercise.

1. How often will your app use _.save_? To save what changes?
2. Will your app buffer changes made by the user in case _.save_ fails? How will you do this? Do you have a general plan for completing the _.refresh_, re-apply (changes to the iM object), _.save_ cycle in cases where the initial save fails?

***
## Adding Additional Functionality

***

## Integration With MVC Frameworks