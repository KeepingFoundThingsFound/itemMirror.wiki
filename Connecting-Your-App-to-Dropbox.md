**Connecting Your App to Dropbox**

Now that we have our app profile created on Dropbox's site it's time for us to actually put the logic in place for our application to get file information from Dropbox when the user signs in. We're going to accomplish this by linking a button on our page to a function that opens a pop-up window for the user to log in to dropbox.


***


**Creating a Simple oAuth Pop-Up Window**

First, we're going to need to create a simple html page that authorizes the user's Dropbox account. Accomplishing this is as simple as making a small html page that calls Dropbox.AuthDriver.Popup.oauthReceiver().
Here's an example of a page you might make : 

```js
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


***


**Creating a Dropbox Client Object**

Now that we have our sign-in page set up, all we need to is route the user to that page and save the information we receive for use in our application. To begin, we need to create a Dropbox client instance when the user first opens up our page. This is accomplished by passing a JSON object with our app's key and secret key into Dropbox API's client object. We then need to set up the driver to open up our popup page when it starts the authentication process. As well as making the Dropbox Client object, it'll be important to make some global variables for use in other places in the app.
This is what that process might look like:

```js
//Global Variables
var store, // The current store, will be important for integrating Google Drive authentication later
    dropboxClientCredentials, // Credentials used to authenticate Dropbox Client
    dropboxClient, // Dropbox Client object
    authenticatedClient = null; // Variable we'll set to the authenticated Dropbox Client after authentication is successful

// Creating the JSON object with our (example) app keys
dropboxClientCredentials = {
	key: '2jxsw4examplep7',
	secret: '6bd9lexample4b0'
};

// Make an new instance of a Dropbox Client with our credentials
dropboxClient = new Dropbox.Client(dropboxClientCredentials);

// Tell the client to open up our popup on authentication
dropboxClient.authDriver(new Dropbox.AuthDriver.Popup({
	receiverUrl: ./thefilepathtopopupwindowhtml/oauthreciever.html
}));
```

**NOTE :** It's never good practice to include your apps keys and receiver URL in your JavaScript itself - instead make a config file with all of this information in it to make your keys more secure.

***

**Additional Dropbox Functions**

It might be important to have access to some other simple Dropbox Client functions, so we'll make some!

Disconnecting The Dropbox Client:

```js
// Signs current client out of Dropbox
function disconnectDropbox() {
	dropboxClient.signOut();
}
```

Getting the Current Client Object:

```js
// Returns current client (if there is one)
function getClient() {
	return authenticatedClient;
}
```

***

**Button Logic**

Now it's time to actually link the button to the Dropbox popup page:

```js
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
