# Application Development Tutorial
## Table of Contents
- [Introduction to iM](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/App-Development-Tutorial#intro)
- Initialization (Behind the scenes)
  - Quick overview on getting app keys (app and secret) for Dropbox / Google Drive
  - Point reader to documentation for using oAuth 2.0 (assuming they know how to authorize Dropbox / Google Drive)
- iM Basics
  - Very basic rendering of an iM object
    - Show all associations on page
    - Then, separate in to grouping items / non grouping items
    - Introduction to DisplayText
  - Navigation examples
  - Create iM from associated grouping item
  - Traverse back to parent (prev)
  - Add Simple operations 
    - Delete
    - Rename
    - Show in cloud store
- Namespace attributes
  - Create a new namespace attribute
  - Access an existing namespace attribute
  - Alter an existing namespace attribute
- Adding additional functionality 
  - Example of in-place editing functionality (FolderDocs)
  - Example of drag & drop X/Y positioning (PictureProjector)
  - Other examples (Tagether/Knitter)

***

## <a name="intro">Introduction</a>

***

## Setup

There are just a few things we need to take care of before we can actually start creating our application. In this section we will go over exactly what needs to be in place before the first lines of code actually get written.

### Dependancies

In order for itemMirror to run properly, you need to ensure you have the proper libraries installed:

- item-mirror.js
  - Found right here at [https://github.com/KeepingFoundThingsFound/itemMirror/](https://github.com/KeepingFoundThingsFound/itemMirror/)
- The official Dropbox Library, dropbox.js
  - Found at [https://github.com/lavelle/dropbox](https://github.com/lavelle/dropbox)
- A link to Google Drive Client Library, client.js
  - Found at [https://apis.google.com/js/client.js](https://apis.google.com/js/client.js)

###Initializing Cloud Stores

Before diving into actually creating an itemMirror application, it's important to create an application profile in the app consoles of any stores we want to use. This will supply us with any app keys we might need in order for our application to safely connect to each store through their api.

#### Dropbox

<img src="http://i.imgur.com/8TGFLXo.png" alt="Dropbox App Console" width="600px" />

**Setting Up Dropbox App**

1. Create an app on the Dropbox API with full dropbox permissions on your [App Console](https://www.dropbox.com/developers/apps/create)
2. Allow for users other than yourself to connect to their Dropbox through your app by pressing the "Enable Additional Users" button to the right of "Development Users". At first, this only allows 100 different individuals to connect to your app - but this can be expanded later by applying for production.
3. Take note of your 15-character app and secret keys, these will be needed to authorize your app in your code.
4. Put the full URL of wherever you're going to put your oAuth Receiver code (more on this in the section below).

**Connecting Your App to Dropbox**

Now that we have our app profile created on Dropbox's site it's time for us to actually put the logic in place for our application to get file information from Dropbox when the user signs in. We're going to accomplish this by linking a button on our page to a function that opens a pop-up window for the user to log in to dropbox.

**Creating a Simple oAuth Pop-Up Window**

First, we're going to need to create a simple html page that authorizes the user's Dropbox account. Accomplishing this is as simple as making a small html page that calls Dropbox.AuthDriver.Popup.oauthReceiver().
Here's an example of a page you might make : 


```
<!DOCTYPE html>
<html lang="en">
<head>
// Make sure to load the correct path to wherever your dropbox script is!
<script src="../../bower_components/dropbox-build/dropbox.js" type="text/javascript"></script>
<script type="text/javascript">
// This command deals with the popup logic
Dropbox.AuthDriver.Popup.oauthReceiver();
</script>
</head>
<body>
// A simple success message to the user
<h1>Dropbox sign-in successful</h1>
<p>Please close this window.</p>
</body>
</html>
```

**Creating a Dropbox Client Object**

Now that we have our sign-in page set up, all we need to is route the user to that page and save the information we receive for use in our application. To begin, we need to create a Dropbox client instance when the user first opens up our page. This is accomplished by passing a JSON object with our app's key and secret key into Dropbox API's client object. We then need to set up the driver to open up our popup page when it starts the authentication process. As well as making the Dropbox Client object, it'll be important to make some global variables for use in other places in the app.
This is what that process might look like:
```
//Global Variables
var store, // The current store, will be important for integrating Google Drive authentication later
    dropboxClientCredentials, // Credentials used to authenticate Dropbox Client
    dropboxClient, // Dropbox Client object
    authenticatedClient = null; // Variable we'll set to the authenticated Dropbox Client after authentication is successful

// Creating the JSON object with our (example) app keys
dropboxClientCredentials = {
	key: 2jxsw4examplep7,
	secret: 6bd9lexample4b0
};

// Make an new instance of a Dropbox Client with our credentials
dropboxClient = new Dropbox.Client(dropboxClientCredentials);

// Tell the client to open up our popup on authentication
dropboxClient.authDriver(new Dropbox.AuthDriver.Popup({
	receiverUrl: ./thefilepathtopopupwindowhtml/oauthreciever.html
}));
```

**NOTE :** It's never good practice to include your apps keys and receiver URL in your JavaScript itself - instead make a config file with all of this information in it to make your keys more secure.

**Additional Dropbox Functions**

It might be important to have access to some other simple Dropbox Client functions, so we'll make some!

Disconnecting The Dropbox Client:
```
// Signs current client out of Dropbox
function disconnectDropbox() {
	dropboxClient.signOut();
}
```

Getting the Current Client Object:
```
// Returns current client (if there is one)
function getClient() {
	return authenticatedClient;
}
```

**Button Logic**

Now it's time to actually link the button to the Dropbox popup page:

```
function connectDropbox() {
    // Set the
    store = "Dropbox";
        // If there is already an authenticated client, don't try to authenticate again
	if(authenticatedClient) {
		console.log('Dropbox authenticated');
	} else {
		console.log('Dropbox authenticating...');
		dropboxClient.authenticate(function (error, client) {
                        // If an error occurs in authentication, log it
			if(error) {
				console.log('Dropbox failed to authenticate');
			} else {
                                // Set global variable to authenticated client
				authenticatedClient = client;
				console.log('Dropbox authenticated');
                                // Construct the root itemMirror object (more on this in next section)
				constructIMObject(store);
			}
		});
	}
}
```

**Common Dropbox Issues**

Invalid URL:


***

#### Google Drive

***

## iM Basics

### Rendering an itemMirror Object on a Web Site

The very core and most basic operation of itemMirror is representing the current cloud store as an itemMirror object. In this first step we are going to:
- Construct the root itemMirror object
- Show all of the associations of the root itemMirror object on the page
- Sort the associations into grouping items and non-grouping items

**Constructing the Root itemMirror Object**

The root itemMirror object is extremely important, as it is the launching point of the iM application. The user will be able to navigate to other iM representations of their cloud store from this initial iM object. It's generally a good idea to save this object as a global variable, as it will most likely be needed throughout the entire application. To initialize this root, we will be using the [itemMirror constructor](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html). 
Here's an example of using the constructor :

```
// When creating the ItemMirror object, the first argument is a string specifying the cloud store you're using
// and the second argument is the callback function which will be executed after that iM object is created
var im = new ItemMirror("Dropbox", function(error, newMirror) {
    if(error) {
        console.log(error);
    } else {
        // Set the global variable to the new itemMirror object
	im = newMirror;

        // Then do whatever displaying of the 
        }
    });
}
```
**NOTE :** Just because this is the "root" itemMirror object of your project, doesn't necessarily mean that it needs to initialize to the "root" of your cloud store. In many cases it might make more sense to start your user at some other point (i.e. some sort of "save where you left off" feature). This will be talked about in more detail later.


**Displaying Associations on Page**

This newly constructed itemMirror contains associations representing all of the files and folders on your chosen root level of your cloud store. Now all that needs to be done is to use this information to display the information accordingly on your page. To do this, we're going to use 

***

## Namespace Attributes

***

## Adding Additional Functionality

***

## Integration With MVC Frameworks