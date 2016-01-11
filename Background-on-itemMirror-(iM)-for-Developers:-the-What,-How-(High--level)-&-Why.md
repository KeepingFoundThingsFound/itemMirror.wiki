**Summary**: _itemMirror (iM)_ is a JavaScript framework providing developers with a uniform, simple way to access and work with information as organized into folders in either Dropbox or Google Drive (with support for more cloud store services on the way).  

Furthermore, iM provides a customizable, extensible and shareable way to associate metadata (persisted as XML) with folders and their contents. Folders can appear and behave in all sorts of new and interesting ways – for example, as **mind maps, fantasy maps**, or **picture collages**.  Folders can represent **people** (friends & loved ones) , **places** (home, workplace, dream place), **projects** and **plans** (what do you want to do today, tomorrow, this year & beyond?).

Moreover, folder structure can provide a kind of scaffolding or skeleton for rapid development of  a new kind  of web-based application. End users, working alone or in groups, from any device or platform, can “apply” these  applications -- interchangeably, “mix & match”, the right tool for the right  job -- to their information even as this information grows (and grows) on the Web.

IM is a win for developers, end users and cloud service providers such as Dropbox or Google Drive.
Key phrases:  Javascript Framework; customizable, extensible metadata; universal labeler, annotator; Web (HTML5) apps (“SPAs”) that work with and grow with cloud store content.

# The “What”
itemMirror (iM) 
* is a JavaScript framework that…
* provides a single, uniform way to work with folders and other  grouping items  no matter where – in which cloud store – these are kept (e.g., Dropbox, Google Drive, OneDrive, etc.) and that
* provides JavaScript developers with a very simple set of methods for a single object class: the iM object where…
* each instance of an iM object represents a folder (or some other grouping item such as an “album” in Facebook or a “notebook” in Evernote).
 
Furthermore, 

* Methods on an iM object) support the persistence  of customizable sets of metadata in association with folders and their structure. (And other grouping items too but from now on when “folder” is used, understand that comments apply more generally to the grouping item). Through this metadata, …
* apps can make folders represent and organize information for any person, place, thing or topic of interest: 
** A friend or loved one, 
o	a kitchen and all of its  appliances,
o	 a road trip (e.g., with subfolders for each day of the trip and sub-subfolders for information concerning hotels, restaurants, activities, etc. for each day of the trip). 
o	The latest on the “slow food” movement.
o	… the possibilities are endless!
	Apps can make folders behave in many new and interesting ways – for example as:
o	tasks with due by and “do where?” reminders, 
o	task lists or checklists where list items grey when complete or “redden” when overdue, 
o	active “smart” searches that target the Web for information relating to a user area of interest (e.g., things to do with “Glimpse” or “Diners, drive-ins and dives near Tacoma”).
	Selected results can be saved through (through links in the folder). 
	The search can be dynamically adjusted to  “learn” from these selections (i.e., to better target similar results in the future).
o	A folder structure can appear as a mind map, a picture collage or even a “fantasy map”
Using iM, developers can take a next step in the development of Web apps (SPAs, “HTML5” apps) that scale (see Figure 1). 
	 Web applications can use an extensible, interconnected network of iM objects (based on folders) as skeletal structure to represent (for example):
o	“Our house” and all of its rooms, their appliances, fixtures, finishes, etc. and all related documentation (warranties, repair records, instruction manuals, maintenance schedules, etc.).
o	A “Family ties” database of relatives, family history, photos, newspaper clippings, etc.
o	A “Road trip” that serves as a trip planner in future tense, a “what  now?” guide in an extended present tense of the actual trip and as a digital scrap album for photos, stories, mementos, etc. of the trip in the past tense.
o	A “life log” diary that records a day by day of nearly _all_ that  a person does or sees – photos taken, credit card transactions, exchanges via emails, tweets and texts, thoughts and “note this” reminders, etc.
o	…. ?????  the possibilities are endless!

 
Figure 1. Many apps work with the same information no matter where stored or how  “grouped”.
Especially important, by using a simple “optimistic” mechanism of concurrency control and  by leveraging access control mechanisms of the store or cloud service provider, iM provides for:
	Componentization and modularization. A “vertical” end-user app  written using iM can pass iM objects back and forth between functions specialized for a service or feature.
	Mix and match use of different iM applications with the same information. A user can freely switch between any number of iM applications as applied to the same information (e.g., in the same folder structure). 
	Groups work with the same information. Friends, family members, team members can share and work with the same information (i.e., as shared  through Dropbox, Google Drive, OneDrive or some other cloud service) from different devices, different platforms with no need to coordinate or “turn take”.

The (High-level) “How” 
Note: This section provides developers with a high-level understanding for how itemMirror works. For step-by-step specifics on the use of itemMirror see <reference to tutorial>.
1.	An iM application, as initiated by the end-user, will typically begin by creating an iM object for the root-level folder in the user’s preferred cloud service. 
In general, an instance of an iM object is created to mirror the structure of a folder. The basic structure of a folder (or any grouping item) is a “noodle” – a node plus outgoing (one-directional) links (Figure 2): 
 
Figure 2. The basic noodle (node + outgoing links) representing the structure of a folder (or Web page or any grouping item).
Two or more links can point to the same node. The link of a node can even point back to itself (Figure 3) In graph theory lingo this means that it is possible to realize a multi-digraph. 
Question: What recent (in the last 25 years) thing do we now use every day has the structure of a multi-digraph?

 
Figure 3. itemMirror can model the structure of  a multi-digraph (e.g., the Web) or any network in which links are directional (one-way) but where a node can be "linked to” from  any number of nodes (including itself) and where any number of links can have the same start and destination nodes.
Question: What recent (in the last 25 years) thing do we now use every day has the structure of a multi-digraph?
Answer: The World Wide Web! Hyperlinks on the Web are directional (one-way). But a web page (as a node) can be pointed to by any number of hyperlinks. (The “Importance” measure of the PageRank algorithm is based upon a recursive assessment of in-links, for example.) Two or more of its links can point to the same page. One or more of its links can even point back to itself.
An application can use the methods available for an iM object to associate metadata at the node-level (i.e. for the node and its links) and for each of a node’s individual links. 
As a “mirror” of a folder, an itemMirror instance, including its metadata, is persisted as an XML fragment according to a XooML2 XML schema. The itemMirror object for a folder is typically persisted in the XML of a simple “xooml2.xml” file contained within the folder itself. When the iM object is mirroring another kind of a grouping item, such as a “tag” in Evernote, an “album” in Facebook, a generic Web page or in other cases where a folder containment model may not apply, the XML fragment  for the grouping item is persisted in other ways – for example, in a MySQL database.  Manipulation of the grouping item and persistence of its iM mirror is determined by drivers as described later in more detail. 
In the parlance of iM (Figure 4), 
	a link is an association 
	and the whole noodle (node + links) is often referred to as a fragment (especially when considering the persistence of an itemMirror object as XML).

 
Figure 4. A mapping of terms & concepts
Drivers to handle grouping items, the xooml2 fragments that “mirror” these items and to synchronize (between item and its “mirror”)
Behind the scenes, iM drivers, working through cloud store APIs , make the necessary translations of iM methods into underlying manipulations in a given store. (iM currently has drivers for Dropbox and Google Drive with more on the way for other cloud stores providers such as Box and Microsoft OneNote.) iM has methods, for example, for all basic “CRUD” operations, which -- as applied to the associations of an iM object – are translated through the API into file system operations in a store: 
	Open a file or subfolder of the folder.
	Create a new file or subfolder under the folder, 
	Move a file or subfolder to an new parent folder, 
	Rename an existing file or subfolder of the folder
	Delete an existing file or subfolder of the folder
Beyond providing for uniform access to basic file system operations, no matter the store or its supporting API, iM also provides two additional, critical features:
1.	Metadata support. iM has a customizable, extensible ability to associate metadata with a folder (or other grouping item) and each of its associations (e.g., representing links to files or subfolders within the folder).
2.	Group support. iM leverages the existing support for saving, syncing  and sharing of a store app (e.g., Dropbox, Google Drive) to provide seamless, shared access to folders and associated metadata by a group of people (e.g., members of a family working  on a family vacation, or members of a work team working on an important project).
Here’s a little more detail on each of these features.
Metadata support. 
iM supports the use of metadata – “data about” – for a folder and its contents. Metadata is persisted as XML. iM provides for support of metadata in several ways:
	Through the “get” and “set” of standard attributes that  are “built” into the xooml2 schema. iM has two standard attributes that developers can use in their applications:
o	displayName is set by default to be the name of the folder but this attribute can be set (setDisplayName) to have a value that is different than (or perhaps an elaboration of) the folder name. 
Note: displayName is a node-level attribute i.e., it applies to the folder as a whole. In the parlance of XML we refer to this as a fragment-level attribute. The idea is the XML describing a given folder is a fragment of the whole picture. Fragments can be pieced together in different ways by different iM apps to form complete “dynamic documents” 
o	displayText, in contrast to displayName, is an not fragment-level but rather association-level. Recall that the iM object for a folder mirrors its structure. The containment of a file or subfolder within a folder is mirrored as a  link, which is called an association in the iM object model. The displayText for the association representing a folder’s containment of (link to) a file or subfolder is set by default, to be the name of the file or subfolder. But this can be set (setAssociationDisplayText) to have a longer, more descriptive value. 
Note: The allowed length of a displayText string can be long (up to 20K characters) so that displayText can represent a paragraph or even a whole “page” of text for an association. An app can also elect to include basic markdown (GitHub variety) to express basic formatting (italics, bold, heading level, itemization and enumeration).
	Through the “get” and “set” of namespace attributes. (See the iM API and search on “namespace” for a full listing of supporting methods.) iM leverages the namespace convention. of XML. The namespace convention of XML is very useful and is currently unique to XML (e.g.,  not found in JSON). Using this support, an iM app can create one or more namespace elements at either of two levels (Figure 5):
o	Fragment-level (node-level) to describe behavior or appearance for a folder (or other grouping item) overall.  
o	Association-level (link-level) to describe behavior or appearance of an association (e.g., representing a contained file or subfolder). For example, the Picture Projector  creates association-level attributes to associate a picture (image) and display location with each of the subfolders of a folder.
Note: in the Xooml2 schema  that is followed in the formatting of a folder’s metadata for persistence (as a text string stored in an  xml file or as the value in a database), namespace attributes are grouped together into namespace elements at  both the fragment-level (i.e., as data representing the folder overall) and the level of each association (e.g., representing a file or subfolder). 
Namespace elements for the folder overall (fragment-level) and for each individual association must be uniquely identified by a URI. Any text string will do as long as it is unique. A URL, for example, that points to your iM application should work just fine. As long as an iM app has a unique URI, this can be used to create a namespace element at both the fragment level and for each individual association. Within a namespace element, an iM app can add as many attributes as desired using names of its choosing without fear of conflict/collision with namespace attributes created by another iM app. 
Internally, iM uses the URI in combination with attribute name to uniquely identify each namespace attribute in a two-step: 1. Use the URI to access the namespace element;  2. Use the attribute name to “get” or “set” the value of a specific attribute. URIs are persisted in the XML “mirror” of a folder and its structure as assigned values of  xmlns attributes .
Note also:   An iM app can create as many namespace elements as they want at both the level of a fragment and each of its associations. Again the only restriction is that namespace elements at both the fragment level and for each individual association must be uniquely identified by a URI. Why would an app wish to work with more than one namespace element for a fragment (i.e., representing folder-level metadata) or for a given association (e.g., representing a file or subfolder)? Normally an app wouldn’t. But one case where this can prove very useful is in a shared use of attributes for a given metadata standard such as that for iCalendar or Dublin Core. The URI to identify the namespace for such a shared bundle of attributes will often be the path to an associated XML schema for the standard . A namespace element so identified can be used (read and written to) by not only the iM app that happens  to create the namespace element but by any other iM app that self-identifies as supporting (and understanding) the standard (and the meaning  and use of attributes defined under the standard). 
 
Figure 5. An iM object (e.g., representing a folder) can have app-specific metadata both at the fragment (node) level and for each individual association (where these may point to subfolders, files, web pages, folders elsewhere or nothing at all).
Finally, there is one other way in which iM supports the addition of a kind of metadata to enhance the description and behavior of a folder and this may be the most important feature of all:
	Given construction of an iM object for a given folder, any iM app  can create one or more phantom associations. “Phantom”!!?? Why phantom? The answer is simple: Although an iM object will _always_ have an association for each file and subfolder in the folder it represents there are times when additional associations are good to create and have for a folder. An association is “phantom” in the sense that it does not correspond to a “real” file or subfolder of a folder. Phantom associations have at least three important uses:
o	To include notes for a folder. The note is simply the displayText of a phantom association. Paragraph-sized notes, as expressed in phantom associations, can take the place of a “readme.txt”.  
o	To point to a web page.  As one special case of createAssociation  an iM app can create a phantom association that points (through its associatedItem attribute) to a web page. Now the displayText for the association can be used in new and interesting ways. For example, a special kind of bookmarking iM app  might extract selected text from an Web page and use as the displayText for a new phantom association. The folder for which this phantom association is created is then a kind of tag. The displayText provides a kind of label for the “bookmark” and might also be used to highlight a region of the web page when as opened through the URL of the associatedItem of the association. Think of this as a “super annotation  system”!
o	Perhaps the most important use for phantom associations is to cross-link from one folder to another folder that is “elsewhere” i.e., not a subfolder of the folder. The cross-linked folder might be somewhere else in the same store as the folder (represented by the iM object). Or the cross-linked folder can be in a completely differently store (i.e., the phantom association might cross-link a Dropbox folder to a folder in Google Drive). Phantom associations used in this manner can be a powerful means to accomplish a more meaningful integration of our information that is otherwise scattered in many different places (devices, services, applications, etc.).
Note: A cross-link phantom association of a folder can even point to the folder itself or to a subfolder in the folder (i.e., there can two or more associations pointing to a subfolder – one “real” as in truly representing the subfolder; the others phantom as additional links to the subfolder). In this regard, it can be seen that phantom associations can be used to create a multi-digraph (as discussed in the previous section) in which folders are nodes and associations are links.
Metadata as summarized in attribute  tables
The metadata that, across iM applications, is associated to a folder and its contents can be conveniently summarized in an attribute table such as Table 1. A small set of common attributes such as displayName (fragment-level) and displayText (association-level) are “built into the XooML2 XML schema. Others  are added through the provision for additional namespaces whether for a metadata standard (e.g., iCalendar or Dublin Core) or specific to the needs of an individual application (e.g., Picture Projector).

Table 1. An attribute table can summarize the metadata, at both the fragment- and association-level, that is used in common (by all apps), by apps supporting a metadata standard and that is specific to individual apps.
	Fragment	Association
Common (across apps)	displayName	displayText
iCalendar		STATUS, DUE 
Dublin Core	Title, Creator, Subject…	
Picture Projector	startFolder	xPosition, yPosition, zPosition, associatedPicture
Another tool…		

Group access
Applications can iM provides a Save and Refresh methods.
<not complete yet. Ignore from here down>
Seamless. Works 
Optimistic concurrency control (use of Etags). 
The following are examples of iM
To work with a folder, create an iM mirror object.
Most common methods are these.
iM object model and its methods model the folder (or any grouping) item as a node + outgoing links = a “noddle”
File manipulation methods nice start. 
But also methods for persisting metadata as attribute value combinations. 
Metadata is persisted as XML. 
Metadata is at two levels in line with the basic “noddle” structure being modeled.
Node level = fragment level
Level of an out-going link = association. 
At two levels. 
Essentially, an iM object “mirrors” a grouping item such as a folder. Applications work with the “mirror”; the drivers translate into underlying operations. 
<give simple example  here>
iM uses XML in order to associate metadata with grouping items. iM metadata is customizable, shareable among applications, and works across OS-platforms via cloud storage services such as Dropbox or Google Drive.
Using metadata, 
The XooML2 schema
Stands for cross-tool markup language.
XooML1 (or just XooML) was for desktop Planz.<ref>
 
Why?
The itemMirror is a win for developers, storing app providers and end users: 
	Developers might use itemMirror drivers so that apps, written once, can work across a range of storing apps such as Dropbox, Google Drive, SkyDrive or even Facebook and Flickr. 
	Storing app providers might provide itemMirror drivers to encourage development to their platforms. 
	End users might freely switch between any number of “itemMirror apps”, applied to the same information. For example, users might switch between different apps to work with information relating to a project, as work moves from planning to execution to retrospective reporting and “story-telling”.
More important, SPAs work interchangeably with one another on the same information  with no need for central coordination. One user working on a Mac might view a folder structure as a fantasy map while another user working from a Windows might view the same structure as a tagging hierarchy used in an Evernote-like application.  
No more silos.
3-way win.
End users
App  developers
Cloud service providers.
Also for larger organizations with legacy data (e.g., in a COBOL database).
The possibilities
Switch between & mix together different stores
device-local file systems (+Dropbox, SugarSynch, SkyDrive…)
mix in the stores for web services (e.g., Facebook through Graph API)
Extract structure as a thing we care about
	in research
	for everyday use
View and work with structure through any number of “surface” applications
Same structure for future, present, ,past
Uses different tools for each “telling”.
Future tense
What do you want to do? What will you do?
tools for brainstorming, planning, making reservations. 
(Extended) present tense
What do you need to do now?
tools for time, task and to-do management. 
Past tense
What happened? What did you do? 
tools to organize photographs, create reports, post for different audiences.
By mirroring we might begin to separate…
 
A Vision
One structure.
A large directed graph.
Used in many ways.
Labeling and placing.
Navigation and search
As a basis for caching and backup.
Through many tools.
Non-disruptive innovation

Glossary
A few terms with simple definitions to make some important distinctions:
•	itemDriver. Given address for grouping item, e.g. associatedItem, access and modifiy this item. Access to and modification of using API of storing application (e.g.,  Dropbox, Google Drive, OneDrive, etc.)
xoomlDriver. Given address for xooml fragment that describes (“mirrors”) a grouping item, e.g. associatedXooMLFragment, get and set this fragment.
Appendices

Terms
Fragment, association, itemMirror object.
Node, link, noddle
Grouping item
A longer “Why?”
A manifesto: Take back our information!
In better world, our information – content and structure – 
•	has an integrated, unified existence independent of any particular device or application. 
•	Just as we use a diversity of tools for the tending of a physical garden, we might then apply a diversity of tools (“the right tool for the right job”) as we tend our growing gardens of information.
The continual export/import of information is a cross we shouldn’t have to bear.
 
Export/import is troublesome
Export/import is “lossy”
Structures in particular are distorted or left behind
And we’re left to wonder: Why must I choose? 
“”I prefer zotero when I'm browsing the net and searching for papers, but I prefer a fully dedicated program like mendeley for later editing and browsing my own collection”. And, from another user on the same discussion board: “I don't want to be locked into using just Mendeley or Zotero”
The export/import model is a holdout from the days of desktop monoliths.
And what does export/import mean now when our information is everywhere on the Web?
Why can’t the applications come to our information instead of vice versa?
•	“application” as in “the act of applying or laying on”.  
•	We apply paint to a house; fertilizer to a garden.
•	Let the application be a thing we apply to our information rather than a thing we to which we “submit”.
But how?
•	Wait for a new operating system to unify everything? Cairo? WinFS?
•	How quaint. Not in a Web-widened world.
•	Wait for a new standard?
•	How long?....
•	Move all our information to a “vault” or a single store like Google Drive?
•	These are just another application.

Take back our information even as we leave it where it is. 
Step 1. Leave the information where it is (for now):
 
Step 2. Model the structure of this information using itemMirror objects. 
a. itemMIrror objects all support the same methods on the front-end but, on the back-end, these methods work with drivers specific to a given “storing” application and its API.
b. These drivers provide read/write access to information structures that are otherwise “siloed” in the application 
Step 3. Now other applications working exclusively through these itemMirror objects might provide complementary ways of working with the information structures: 
 
Step 4. itemMirror objects persist their “mirrors” of structure in synchronized XML fragments according to a “XooML” schema. 
 

Objects persist their “mirrors” in synchronized XML fragments according to a “XooML” schema
 
XooML2
“XooML” pronounced as in “zoom’l”
Web version of XooML (1)
Cross (X)-tool Mark-up Language
Fragments of metadata, one per URI.
Each fragment represents a node and its links.
Fragments collectively define a directed graph (a multidigraph).
Tools knit fragments together on-demand (“lazily”) to create a coherent view (a “document”) 
We need a unit of structure that is…
•	Modular
•	Work on the part (the unit) separate from the whole.
•	Small
•	As small as possible. For speed
•	Well-defined
•	You and I should agree.
•	Fully-expressive in aggregate
Units combine to form the whole
Requirements
Growing room for any number of tools
to persist tool-specific settings as attributes.
No risk of confusion or collision between the attributes used by different tools.

The metadata schema…
Is modular – one “fragment” of metadata per grouping item.
Abstracts common attributes and a basic structure of links.
Allows for representation of tool-specific information that may also influence a user’s perception of structure.
this information is kept in sub-elements identified by namespace declaration (e.g., xmlns=http://kftf.ischool.washington.edu/xmlns/planz).

Drivers
itemDriver
•	Responsible for creating, reading, deleting, and updating items.

xoomlDriver
•	Responsible for creating, reading, deleting, and updating XooML fragments to storage.

syncDriver
More on the grouping item?
The grouping item is a kind of information item whose primary purpose is to group together and provide access to other information items. Folders, tags, “section tabs “ and “pages”(for Microsoft Outlook), “albums” and “groups”  (for Facebook) and “notebooks” as defined (differently) in several applications are each examples of grouping items. 
Alternatively, any information item such as an email or a file or a web page can be regarded as a grouping item. When we do so, we consider the item primarily for its function to represent and provide quick, easy access to other information items (including other grouping items). An ordinary web page, for example, has its own content but also, via its hyperlinks, provides ready access to other Web pages and their content.  
Grouping items are called by different names in different information management applications. Evernote, for example, provides for “notebooks”, “notebook stacks” and “tags”. Microsoft OneNote, an alternate note-taking application, provides for “notebooks”, “section groups”, “sections”, “pages” and “sub-pages”.  A file system like that used in Microsoft Windows or on the Macintosh provides for directories or “folders”. Even indexing and search utilities such as Lucene  can be seen to create a kind of grouping item in the form of a term + links to documents in which the term has been found or to which the term is otherwise associated.
Grouping items differ from one another in many respects such as the manner of their creation and the manner of and restrictions in their use. For example, folders are created by people (except, of course, for all the other folders that are created by desktop applications in the course of their installation and use). Index terms and their lists of associated documents, on the other hand, are created by an indexing utility (though people can exert indirect control over the indexing process through choices made with respect to indexing components such as the word stemmer and the word separator).  
Notwithstanding these and other notable differences, all grouping items share the following features in common:
	A basic “noodle” structure (see Figure 1) consisting of a node + outgoing links. 
	Links point “directly” (i.e., via an address such as a URI that is quickly and unambiguously resolved) to other information items including, when the application allows, to other grouping items. For example, a folder points to its subfolders and files. An Evernote tag points to other Evernote tags and to notes that have been “tagged” by the tag. 
	The grouping item is addressable by one or more URIs. Through these URIs the node of a grouping item can, in turn be addressed by other grouping items.
	The grouping item often has a name or a label by which it is represented in displays..
 
Figure 6. The explicit structure of a grouping item is a "noodle" (node + outgoing links).
The grouping item. Only a decade ago, the demise of folders was seen as imminent .  Not so! Instead the folder model i.e., the semantics of folders, has made the journey from desktop to the web as manifest in all the major cloud services. Gmail which once was strongly tag-based (“labels”) now provides support for folder organization Though each of these services realizes “folders” in different ways they each support essentially the same semantics for folders (e.g., move a folder and all of its content moves too). 
For example, a folder structure as shared through a cloud services such as Dropbox can serve as a useful kind of scaffolding or structure for single-page (web) applications. One way to do this is through the itemMirror platform as this was described in the “Taking Back Our Information Series” of  Chapter 8, Part 2 of this “The Future of Personal Information Management” series (“Transforming Technologies to Manage Our Information)  itemMirror  that can then leverage the cloud service’s support for sharing. ItemMirror also provides the means to associate metadata with a folder and its “links” i.e., to files, subfolders and “notes” (called “phantom associations” in the itemMirror object model).
Given drivers to work with supported APIs, iM can work with a much wider range of grouping items such as, for example,  “albums” and “groups” in FaceBook or “notebooks” and “tags” in Evernote. Drivers could even target a standard web page as a grouping item (e.g., where the page “groups” together a set of links pointing to other web pages).

Different structuring constructs
Application	Structuring 
Outlook	Folders
OneNote	Notebooks, Sections (top), Pages (right-hand)
Evernote	Notebooks, Tags (in a hierarchy).
Remember The Milk	Lists, Tags
facebook	Groups, Albums, FriendLists, …
