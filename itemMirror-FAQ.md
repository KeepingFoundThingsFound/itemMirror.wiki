# What is ItemMirror?

ItemMirror is a way to take back the information that we have scattered throughout the web. There are many places that information can be stored online: Dropbox, Google Drive, Sky Drive, Evernote, and countless others that are popping up. We use these services to store a variety of information. The problem is that using these services together is a hassle. The more scattered our information becomes, the more difficult it becomes to organize it. More problematic is that the _way_ that the information is stored isn't always the same. Files, databases and URLs are all valid ways to store and organize information, but don't quite work in tandem with one another.

ItemMirror is designed as a library that gives users the ability to interact with their information, without worrying about _where_ or _how_ that information is stored. It's also designed so that it can use different information platforms together. This means you could interact with information in Google Drive and Dropbox without any issues at all.

# Why not just use Dropbox/Skydrive/Google Drive?

ItemMirror sacrifices depth for breadth. If you were to design an application exclusively around one platform, then you would have access to features specific to that platform. However, you then limit your application because the user then has to that platform. With ItemMirror, the platform is completely irrelevant. The focus is on the interaction of information not only on individual platforms, but between them.

## What Platforms are Currently Supported?
Dropbox is the only platform that is supported as of now. However, ItemMirror is designed such that as soon as another platform is supported, it should be able to instantly allow for use of that new platform. Some changes will need to be made to Dropbox-only ItemMirror apps, but after this transition it will no longer be necessary. Additionally, this transition should be minimal, as only the code supporting session startup will need to be modified.

# What is an "Item" in ItemMirror?
The items in ItemMirror are representations of the actual items on the storage platform. Some of them are actual 1:1 representations of the objects that the storage platform has. However, items could also be links to other items.

## Non-Grouping Item

These are singular items that have no other types of items. These are analogous to files in a file system, but can represent whatever works for the platform. For instance by manipulating 

## Grouping Item

These are items that contain other items (either grouping or non-grouping items). These are analogous to folders in a file system. Of course, just as with non-grouping items, these can represent far more than folders.

## Fragments

Fragments are how ItemMirrors persist. XooML is used to store the actual information. Each fragment has namespace data, that can optionally store information in a given namespace (either for a specific application, or a shared space for applications to communicate with one another). 

## Associations

Associations are the meat and potatoes of ItemMirror. Associations are part of a given fragment, and don't exist alone. Associations have a set of properties which are visible to all ItemMirror applications, but like fragments, can have namespace data and namespace attributes. This allows individual applications to prosper, but prevents ItemMirror applications from stepping over each other (so long as the namespace is unique to applications or a standard).

### Phantom Associations
These are associations that don't exist on the actual storage platform. Instead they are stored internally within the XooML. A phantom association can be a link to any other association. These are very useful for creating links between platforms! It for instance, would allow you to add a Google Drive folder to a Dropbox folder. It could also link to something more general, like a webpage.

# How Does it Work?

ItemMirror is the javascript library that is used to create and interact with the information in the more abstract form. However, in order to actually do anything, it first has to take the data on the platform and exchange it in a more communicable form. Each storage platform has three specific drivers that are required for it to work with the ItemMirror ecosystem.

## Item Driver

The item driver is used to actually perform "real" operations on a storage platform. For instance, the Dropbox item driver allows it to write / copy / delete files.

## [XooML Driver](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/XooML-Driver)

The XooML driver is used for persisting the XooML on the actual storage platform. In some cases, this is almost identical to the item driver for the same platform, but it's kept as a separate driver to allow for the flexibility as different types of platforms are introduced.

## [Sync Driver](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/Sync-Driver)

The Sync Driver is used for handling the oddities that are introduced by having an abstraction on top of a storage platform. The sync driver relies on both the XooML and item driver for a platform, and independent of the actual platform. This means that the same sync driver can be used for a variety of platforms if the syncing process works.