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
- [Lesson Five: Fun with Associations](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/App-Development-Tutorial#lesson4)
- **[Exercise Five: Fun with Associations](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/App-Development-Tutorial#exercise4)**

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

## <a name='lesson5' >Lesson Five: Fun with Associations</a>

In previous lessons, you have learned:

1. How to crate an initial iM object (typically representing the root-level folder of a cloud store as managed by a service such as Dropbox or Google Drive).
2. For a given iM object, how to crate a new iM object from one of its associations (_.createItemMirrorForAssociatedGroupingItem_) providing this association represents a grouping item such as a subfolder (_.isAssociationAssociatedItemGrouping_).
3. For a given iM object how to go back (“up”) to a creator (“parent”) iM object (_.creator_ — if  __NULL__ then the iM object represents the root-level folder).

Using 1 thru 3 above, your app can support navigation to anywhere in the folder hierarchy of a cloud store. You have also learned:

- to _add_ and _set_ namespace attributes both at the fragment-level for an iM object overall and the folder it represents) and at the level of an association (e.g., representing a subfolder or file).

and you have learned that :

- An iM object mirrors a folder (or other grouping item) such that every file or subfolder of the folder is represented by an association in the iM object and, conversely, every association represents a “reality” of the folder — i.e., either a file or a subfolder within. 

In this lesson, we will explore further how methods for associations can be used to enhance and extend the contents of a folder and whatever you wish for this folder to represent whether this be a person in your life, a course you are taking, alternatives for apartment rental or leads on an internship for the summer. 

Until now thru these lessons, the associations in an iM object for a folder have  represented either subfolders or files for the folder. In this lesson, you will also learn how to create associations in an iM object that represent neither. These are called _phantomAssociations_.

“Phantom” as in __“Something apparently seen, heard, or sensed, but having no physical reality”__ ([https://en.wiktionary.org/wiki/phantom](https://en.wiktionary.org/wiki/phantom)).

In our world of information, “reality” is defined by the actual files and folders of a store as communicated to itemMirror through _item drivers_ that work with services such as Dropbox or Google Drive. Any iM object _iMc_ representing a folder F can have zero or more phantom associations. A phantom association of _iMc_ does not represent a file or subfolder of F.

Creation of a phantom association is easy. For a given iM object simply invoke the .createAssociation method with case 1 or case 2:

- __Case 1:__ “Simple text association declared phantom.”. The association does not represent a file or subfolder (_.localItem_ is NULL)  and it is not associated with anything else like a web page (associatedItem is NULL). Like other associations, a simple phantom association has namespace metadata and it has its _displayText_ which can be paragraph or longer in length.

- __Case 2:__ “Link to existing non-grouping item, phantom.. This can be a URL”  Case 2 is most commonly used to make an association to a web page (_associatedItem_ is set to the URL of the web page) so that the association functions like a bookmark. 

Though a phantom association (under either Case 1 or Case 2) does not represent a file or subfolder, in all other respects it is like any other association. In particular, your app can create and set namespace attributes for a phantom association just like any other association.

Why create phantom associations? Two reasons below match up (in reverse order) with cases above:

- __Web references.__ A phantom association can represent a web reference (bookmark) to anything on the Web. Use _.setAssociationDisplayText_ to set displayText for this association to be the title of the web page, an excerpt from the web, your own notes on the page as a reminder to you later of why you thought a reference to the page was worth keeping or “pack” the displayText  to include all three — title, excerpt &personal note. (User Markdown syntax to distinguish).

  Further, this reference can be placed within your active file folders where much of your attention is likely to be already e.g., as you work to complete a project represented by the folder. There is no need to take time and trouble to maintain a separate organization of bookmarks, whether in the browser or an online bookmarking service. Web references in active file folders addresses a basic problem with today’s bookmaking tools: That people may create lots of bookmarks and never use them! They may in fact forget completely that they have them!! Finally, because itemMirror works with cloud store service providers, it is able to leverage features of saving, sharing and syncing as supported through these provides.  Sync your web references between devices; share them with friends, family and teammates.

- __Notes.__ Even simple phantom associations (_.createAssociaiton_, case 1) i.e., associations representing neither local files nor subfolders (_.localItem_ = NULL) nor even a web reference (_.associatedItem_ = NULL) can still have many uses. Use _.setAssociationDisplayText_ to set displayText for this association to be the text (including Markdown syntax) for an entire “readme” if you like — and use instead of a separate readme file. Or, for better style, have several simple associations — each representing a paragraph-sized chunk of text with markdown formatting.

Metadata!!! — _displayName_, _displayText_, fragment-level and association-level namespace attributes … it’s all metadata. Metadata can be used by your iM app so that file folders, as represented by iM object(s), can appear in many new, fun and useful ways.

***

#### Objectives

Try...

1. creating a phantom association either as simple (_.createAssociation_, case 1) or pointing to a web page (_.createAssociation, case 2_).
2. creating an association to represent a subfolder (with the side effect that the subfolder is actually created). This is _.createAssociation_, case 7.
Note: What about other cases of _.createAssociation_? i.e., cases 3,4,5 & 6? These are not yet supported.

#### Key Methods

- createAssociation, cases 1, 2 & 7

#### Additional Methods that Relate

- _setAssociationDisplayText_ — the complement to getAssociationDisplayText.
- _getAssociationAssociatedItem_ — especially useful when the associated item is a web page (to get its URL).
- _deleteAssociation_ — __Warning!__ If the association represents a local file or subfolder then itemMirror (working through the itemDriver) will attempt to delete this local file or subfolder! It is up to your app (in its UI) to confirm as in “Are you sure you want to delete this association and the associated [file | subfolder] <localItem>?” with options for Yes or No (No selected by default).
- _renameAssocaitionLocalItem_ — similar to deleteAssociation, this method actually changes (renames) the associated file or subfolder.
- _isAssociationPhantom_ — Boolean. Essentially checks the _localItem_ attribute for the association. If null then return TRUE else FALSE.
- _upgradeAssociation_ — can only be applied to a simple phantom association. Create a local subfolder using specified localItem argument or, if not provided, then attempt to generate a reasonable name for the new subfolder using _displayText_ attribute for association. _.upgradeAssocation_ is especially useful in outlining and brainstorming apps (e.g., “[MindCloud](https://www.youtube.com/watch?v=K5SBhutdGIQ&feature=youtu.be)”) where the user may start out with a simple note but then later wish to “expand” or to group the note and other notes under a larger groping item (an iM object for the new subfolder).

#### Addiional Methods not yet Supported

We list these for the sake of tutorial completeness. You should be able to complete your web app without these methods but if you have one method or a few methods that you feel would be especially useful in your app, please let us know and we’ll consider their implementation in time for the finals week demonstration

- _copyAssociation_ (not yet supported). This does not “copy” the local item! But the method does copy (to a “clipboard”) all namespace metadata for the association. Note: When _.copyAssociation_ is supported then _.deleteAssociation_ (above) will be extended so that an association’s namespace metadata is also copied to the itemMirror clipboard when it is invoked i.e., .deleteAssociation will work much like a “cut” —  with the next method in this list providing the companion “paste”.
- _pastePhantomAssociation_ (not yet  supported) — using the data of the clipboard, form a new association with all metadata the same as the association that was “copied” or “cut” (deleted) but generate a new GUID as association ID.
- _moveAssociation_ (not yet supported). Move an association and, if relevant, its file or subfolder from one itemMirror object (and the folder it represents) to the itemMirror object provided in the argument (and the folder it represents). 
- _openAssociationAssociatedItem_ (not  yet  supported). With parameters to open in 1. The Web browser 2. A web app provided by the cloud store provider (when localItem is non-null) or (someday when APIs support) in an app (e.g., MS Word, or Windows Explorer) of the computer.

## <a name='exercise5' >Exercise Five: Fun with Associations</a>

For this exercise, work with Dropbox.

_Special note for students in Teams A, B and C of the spring._ As nearly as possible, please do this exercise through the UI of your app i.e., rather than building a special dummy app. Each of your apps should, in one way or another, support the display of phantom associations — though, in a pinch, the “message exchange” described below could be done through the _displayText_ of new subfolders (_.createAssociation_, case 7).  But hopefully, you’ll use phantom associations! In the draft specs I recently placed out on the share in a new “spec” subfolder  under each team folder, this will vary team by team depending on your app:

- __Team A__, Life Canvas: An option for the iM object on display (representing a folder), to display not just associations representing subfolders but all associations of the iM object (i.e. including associations for files and including phantom associations).
- __Team B__, Timeplates: A right click option for a cell, representing a subfolder (e.g., “lodging for Day 2”), in the primary trip-planning table to see a second table where subfolder contents, as represented by associations in an itemMirror object created to mirror this subfolder, are displayed as rows in the table. This display can include phantom associations as well as associations for files and sub-subfolders. 
- __Team C__. lOOkmarks: Click the button to the right of a folder listed in the main dialog to see a second dialog in which all contents of the folder, including phantom associations, can be listed.

As a small addition to the apps, you UI could also include the ability to add new associations (_.createAssociation_, case 1, 2 & 7) as follows:

- __Team A__, Life Canvas: Right click in an empty space on the canvas to see a dialog with options to __Add__ a note (simple phantom association with text box for note), a web reference (similar to note but with addition field for URL) or a folder (similar to note with additional field for folder name).
- __Team B__, Timeplates: Option in second table i.e., in the feature comparison table for contents of sub-subfolder represented by a cell in the primary, planning table (e.g., for “lodging” under “Day 1”) to __Add an Alternative__ with text boxes for display text (“description”?) and web page (but this is optional).
- __Team C__, lOOkmarks: Already supported by design! … albeit for creation of a phantom association to web page (_.createAssocation_, case 2). With web page in view (in Chrome), click the extension icon, see the dialog with active folders, click on a folder, add a “memo” (to be the _displayText_ for the association that is created, and then __Save__.

With assumptions above in place for your app you’re well on your way to completing your app!
The steps below are described at an abstract level. These can be done mostly (completely) through the UI  of your app where exact steps will, of course, vary according to the UI of your team’s app (and the functionality it exposes).
Regardless of team or app, your challenge is to use your app to accomplish a very primitive (and, to be frank not particularly useful) kind of messaging between people. You’ll work in pairs or everyone on your team work on the exercise if you like but with each of you working from a separate computer (or mobile device) and through a separate instance of your team’s app.

Steps:

Steps assume your app can already establish a session with your cloud store of choice (Dropbox or Google Drive) and construct the necessary itemMirror object or objects to get to “where the action is” for your app.
 
1. Ahead of the actual exercise, agree on a “meeting room” i.e., a folder F for which an itemMirror object, _iMc_, can be constructed and its associations displayed to pass messages back and forth (i.e. as _displayText_). The folder should be somewhere under your team’s subfolder under the “sandbox” folder (in the Dropbox share). Construct this folder as needed and do basic setup so that this folder is in view for each person involved in the exercise. This setup will vary with the app:
  - __Team A.__ One person creates the folder either via Dropbox web UI or via a desktop file manager (if the Dropbox desktop applet for syncing is installed). Each person involved in the exercise should then navigate so that the itemMirror object for this folder is on display. Ideally, do this in one session, exit Life Canvas, and then start a second session of Life Canvas in order to test and verify that the Life Canvas preserves state (last folder in view) from one session to the next. Each person should then also select the option to “Show everything” (not just subfolders).
  - __Team B.__ One person creates a project folder (i.e., for a trip to be planned such as “summer vacation in Chile”) either via Dropbox web UI or via a desktop file manager (if the Dropbox desktop applet for syncing is installed) or possibly even via Life Canvas! Then navigate (how?) so that this is the target folder in Timeplates. 
    - Now create a plan for this folder which will then appear as the planning table  (primary UI in Timplates) i.e., through the UI (with its dialog for questions about the vacation — # days, locations, events per day, etc.) construct a table view that represents underlying subfolders for days of the vacation (“Day 1”, “Day 2”, etc.) and sub-subfolders for events per day (“morning activity”, “dinner”, “lodging” 
    - Each person involved in this exercise (including the person who created the planning table), from their own separate instance of Timeplates, should also navigate so that this planning table is in view in view. 
    - Each person should then (by prior arrangement) should also right-click on the same cell in this table to see a secondary “feature” table in which the all associations for the itemMirror object, constructed for the sub-subfolder represented by the cell (e.g., “lodging” under “Day 3”), are in view (in the feature table).
  - __Team C.__ Each person involved in the exercise does what is needed via lOOkmarks to insure that folder F is among the “active” folders listed when the icon for the extension is clicked.”.
2. Now, with no further communication, each person should just start “messaging” to see what happens! Send something funny! Across teams and apps, your messages are simply the _displayText_ of a newly created association. But note that you’ll “send” your message differently depending upon your team and your team’s app:
  - __Team A.__ For _iMc_ on display (as a “canvas”) right click in an empty space to “Add” a “Note”. 
  - __Team B.__  With the feature table in view, select an option to “Add” an alternative. Add your message in the “description” field for this alternative.
  - __Team C.__ With web page in view (in Chrome), click the extension icon, see the dialog with active folders, click on the folder you all agreed to (for the “meeting”, add a “memo” (to be the _displayText_ for the association that is created), and then __Save__.
3. What happens? Do you see your “message”? Do you see the message of another person from your team who is participating in the exercise? The answers may again vary depending upon your team’s app:
  - __Team A.__ You should see your message (i.e., on the canvas as a new note, web reference or even a new subfolder). But you or may not see the message from another person Try adding another message. Do you now see a message from other people involved in the exercise? Why would this be? (Hint: Go back and review Lesson 4).
  - __Team B.__ Similar to the case of Team A, you should see your message i.e., in an added row of the feature table (e.g., for lodging under Day 3). But you may or may not see the message from another person. Try adding another message. Do you now see a message from other people involved in the exercise? Why would this be? (Hint: Go back and review Lesson 4)
  - __Team C.__ You won’t see your message nor the messages of anyone else until you do the following:
    - Click the extension again.
    - Click the button to the right of the folder F you have agreed upon (as the “meeting” place).
    - Now you should see your “message” (as _displayText_ in a newly created association where _associatedItem_ has as value the URL for the webpage from which you the Save previously.
    - You should also see the messages from other people too! Compare with Team A. What’s the difference.  (Hint: again the answer can be found in Lesson 4).

***

#### Questions:

1. Earlier it was noted that messaging in the manner of this exercise (as this varies team by team) might not be so useful. Why not? 
2. An obvious answer is that none of your  apps was designed to do messaging. How might you build an iM app that does do messaging? (Hint: _.refresh_ is involved). How might this messaging app be useful? (Hint: exchanges situated by a project folder would be very useful).
3. Would it make sense to expose a _.refresh_ option in you app? Why or why not?
4. What if for the people exchanging messages, exchange was not done through different instances of the same app but, instead, through different apps? Suppose, for example, a person from each of your teams tried to exchange messages with a person on another team where each person used their team’s app. How might this work?
5. How might things work differently with Google Drive vs. Dropbox?