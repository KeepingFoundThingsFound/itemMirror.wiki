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
- Integration with Angular / MVC framework
  - Can borrow / point to certain areas of Caleb's iM Angular tutorial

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



***

#### Google Drive

***

## iM Basics

***

## Namespace Attributes

***

## Adding Additional Functionality

***

## Integration With MVC Frameworks