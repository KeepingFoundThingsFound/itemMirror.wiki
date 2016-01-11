<div class="WordSection1">

itemMirror (iM) for Developers:

the What, How (High -level) & Why

**Summary:** _itemMirror_ (iM) is a JavaScript framework providing developers with a uniform, simple way to access and work with information as organized into folders in either Dropbox or Google Drive (with support for more cloud store services on the way). <span style="mso-spacerun:yes"> </span>

Furthermore, iM provides a customizable, extensible and shareable way to associate metadata (persisted as XML) with folders and their contents. Folders can appear and behave in all sorts of new and interesting ways – for example, as **mind maps, fantasy maps**, or **picture collages**. <span style="mso-spacerun:yes"> </span>Folders can represent **people** (friends & loved ones) , **places** (home, workplace, dream place), **projects** and<span style="mso-spacerun:yes"> </span> **plans** (what do you want to do today, tomorrow, this year & beyond?).

Moreover, folder structure can provide a kind of scaffolding or skeleton for rapid development of<span style="mso-spacerun:yes"> </span> a new kind<span style="mso-spacerun:yes"> </span> of web-based application. End users, working alone or in groups, from any device or platform, can “apply” these<span style="mso-spacerun:yes"> </span> applications -- interchangeably, “mix & match”, the right tool for the right<span style="mso-spacerun:yes"> </span> job -- to their information even as this information grows (and grows) on the Web.

IM is a win for developers, end users and cloud service providers such as Dropbox or Google Drive.

**Key phrases:** <span style="mso-spacerun:yes"> </span>**Javascript** **Framework**; **customizable, extensible metadata; universal labeler, annotator**; **Web (HTML5) apps** (“**SPAs**”) that work with and grow with cloud store content.

# The “What”

itemMirror (iM)

<span style="font-family:Wingdings;mso-fareast-font-family:Wingdings;mso-bidi-font-family:
Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>is a JavaScript framework that…

<span style="font-family:Wingdings;mso-fareast-font-family:Wingdings;mso-bidi-font-family:
Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>provides a single, uniform way to work with folders and other<span style="mso-spacerun:yes"> </span> _grouping items[<span class="MsoFootnoteReference"><span style="mso-special-character:footnote"><span class="MsoFootnoteReference">**<span style="font-size:11.0pt;line-height:107%;font-family:&quot;Calibri&quot;,sans-serif;
mso-ascii-theme-font:minor-latin;mso-fareast-font-family:Calibri;mso-fareast-theme-font:
minor-latin;mso-hansi-theme-font:minor-latin;mso-bidi-font-family:&quot;Times New Roman&quot;;
mso-bidi-theme-font:minor-bidi;mso-ansi-language:EN-US;mso-fareast-language:
EN-US;mso-bidi-language:AR-SA">[1]</span>**</span></span></span>](#_ftn1)_ no matter where – in which cloud store – these are kept (e.g., Dropbox, Google Drive, OneDrive, etc.)and that

<span style="font-family:Wingdings;mso-fareast-font-family:Wingdings;mso-bidi-font-family:
Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>provides JavaScript developers with a very simple set of methods for a single object class: the _iM object_ where…

<span style="font-family:Wingdings;mso-fareast-font-family:Wingdings;mso-bidi-font-family:
Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>each instance of an iM object represents a folder (or some other grouping item such as an “album” in Facebook or a “notebook” in Evernote).

Furthermore,

<span style="font-family:Wingdings;mso-fareast-font-family:Wingdings;mso-bidi-font-family:
Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>Methods on an iM object) support the persistence<span style="mso-spacerun:yes"> </span> of <span style="color:red">customizable sets of metadata</span> in association with folders and their structure. (And other grouping items too but from now on when “folder” is used, understand that comments apply more generally to the _grouping item_). Through this metadata, …

<span style="font-family:Wingdings;mso-fareast-font-family:Wingdings;mso-bidi-font-family:
Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>apps can make folders <span style="color:red">represent and organize</span> information for any person, place, thing or topic of interest:

<span style="font-family:&quot;Courier New&quot;;mso-fareast-font-family:&quot;Courier New&quot;"><span style="mso-list:Ignore">o<span style="font:7.0pt &quot;Times New Roman&quot;">  </span> </span></span>A friend or loved one,

<span style="font-family:&quot;Courier New&quot;;mso-fareast-font-family:&quot;Courier New&quot;"><span style="mso-list:Ignore">o<span style="font:7.0pt &quot;Times New Roman&quot;">  </span> </span></span>a kitchen and all of its<span style="mso-spacerun:yes"> </span> appliances,

<span style="font-family:&quot;Courier New&quot;;mso-fareast-font-family:&quot;Courier New&quot;"><span style="mso-list:Ignore">o<span style="font:7.0pt &quot;Times New Roman&quot;">  </span> </span></span><span style="mso-spacerun:yes"> </span>a road trip (e.g., with subfolders for each day of the trip and sub-subfolders for information concerning hotels, restaurants, activities, etc. for each day of the trip).

<span style="font-family:&quot;Courier New&quot;;mso-fareast-font-family:&quot;Courier New&quot;"><span style="mso-list:Ignore">o<span style="font:7.0pt &quot;Times New Roman&quot;">  </span> </span></span>The latest on the “slow food” movement.

<span style="font-family:&quot;Courier New&quot;;mso-fareast-font-family:&quot;Courier New&quot;"><span style="mso-list:Ignore">o<span style="font:7.0pt &quot;Times New Roman&quot;">  </span> </span></span>… the possibilities are endless!

<span style="font-family:Wingdings;mso-fareast-font-family:Wingdings;mso-bidi-font-family:
Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>Apps can make folders <span style="color:red">behave</span> in many new and interesting ways – for example as:

<span style="font-family:&quot;Courier New&quot;;mso-fareast-font-family:&quot;Courier New&quot;"><span style="mso-list:Ignore">o<span style="font:7.0pt &quot;Times New Roman&quot;">  </span> </span></span>tasks with due by and “do where?” reminders,

<span style="font-family:&quot;Courier New&quot;;mso-fareast-font-family:&quot;Courier New&quot;"><span style="mso-list:Ignore">o<span style="font:7.0pt &quot;Times New Roman&quot;">  </span> </span></span>task lists or checklists where list items grey when complete or “redden” when overdue,

<span style="font-family:&quot;Courier New&quot;;mso-fareast-font-family:&quot;Courier New&quot;"><span style="mso-list:Ignore">o<span style="font:7.0pt &quot;Times New Roman&quot;">  </span> </span></span>active “smart” searches that target the Web for information relating to a user area of interest (e.g., things to do with “Glimpse” or “Diners, drive-ins and dives near Tacoma”).

<span style="font-family:Wingdings;mso-fareast-font-family:Wingdings;mso-bidi-font-family:
Wingdings"><span style="mso-list:Ignore">§<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>Selected results can be saved through (through links in the folder).

<span style="font-family:Wingdings;mso-fareast-font-family:Wingdings;mso-bidi-font-family:
Wingdings"><span style="mso-list:Ignore">§<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>The search can be dynamically adjusted to<span style="mso-spacerun:yes"> </span> “learn” from these selections (i.e., to better target similar results in the future).

<span style="font-family:&quot;Courier New&quot;;mso-fareast-font-family:&quot;Courier New&quot;"><span style="mso-list:Ignore">o<span style="font:7.0pt &quot;Times New Roman&quot;">  </span> </span></span>A folder structure can appear as a mind map, a picture collage or even a “fantasy map”

Using iM, developers can take a next step in the development of Web apps (SPAs, “HTML5” apps) that scale (see Figure <span style="mso-no-proof:yes">1</span>).

<span style="font-family:Wingdings;mso-fareast-font-family:Wingdings;mso-bidi-font-family:
Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span><span style="mso-spacerun:yes"> </span>Web applications can use an extensible, interconnected network of iM objects (based on folders) as skeletal structure to represent (for example):

<span style="font-family:&quot;Courier New&quot;;mso-fareast-font-family:&quot;Courier New&quot;"><span style="mso-list:Ignore">o<span style="font:7.0pt &quot;Times New Roman&quot;">  </span> </span></span>“Our house” and all of its rooms, their appliances, fixtures, finishes, etc. and all related documentation (warranties, repair records, instruction manuals, maintenance schedules, etc.).

<span style="font-family:&quot;Courier New&quot;;mso-fareast-font-family:&quot;Courier New&quot;"><span style="mso-list:Ignore">o<span style="font:7.0pt &quot;Times New Roman&quot;">  </span> </span></span>A “Family ties” database of relatives, family history, photos, newspaper clippings, etc.

<span style="font-family:&quot;Courier New&quot;;mso-fareast-font-family:&quot;Courier New&quot;"><span style="mso-list:Ignore">o<span style="font:7.0pt &quot;Times New Roman&quot;">  </span> </span></span>A “Road trip” that serves as a trip planner in future tense, a “what<span style="mso-spacerun:yes"> </span> now?” guide in an extended present tense of the actual trip and as a digital scrap album for photos, stories, mementos, etc. of the trip in the past tense.

<span style="font-family:&quot;Courier New&quot;;mso-fareast-font-family:&quot;Courier New&quot;"><span style="mso-list:Ignore">o<span style="font:7.0pt &quot;Times New Roman&quot;">  </span> </span></span>A “life log” diary that records a day by day of nearly _all_ that<span style="mso-spacerun:yes"> </span> a person does or sees – photos taken, credit card transactions, exchanges via emails, tweets and texts, thoughts and “note this” reminders, etc.

<span style="font-family:&quot;Courier New&quot;;mso-fareast-font-family:&quot;Courier New&quot;"><span style="mso-list:Ignore">o<span style="font:7.0pt &quot;Times New Roman&quot;">  </span> </span></span>…. ?????<span style="mso-spacerun:yes"> </span> the possibilities are endless!

<span style="mso-no-proof:yes">![](itemMIrror%20for%20developers,%20the%20What,%20Why%20&%20How%20-%20Copy_files/image002.png)</span>

<a name="_Ref434814718">Figure</a> <span style="mso-bookmark:_Ref434814718"><span style="mso-no-proof:yes">1</span></span><span style="mso-bookmark:_Ref434814718"></span>. Many apps work with the same information no matter where stored or how<span style="mso-spacerun:yes"> </span> “grouped”.

Especially important, by using a simple “optimistic” mechanism of [concurrency control](https://en.wikipedia.org/wiki/Optimistic_concurrency_control) and<span style="mso-spacerun:yes"> </span> by leveraging access control mechanisms of the store or cloud service provider, iM provides for:

<span style="font-family:Wingdings;mso-fareast-font-family:Wingdings;mso-bidi-font-family:
Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>**Componentization and modularization**. A “vertical” end-user app<span style="mso-spacerun:yes"> </span> written using iM can pass iM objects back and forth between functions specialized for a service or feature.

<span style="font-family:Wingdings;mso-fareast-font-family:Wingdings;mso-bidi-font-family:
Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>**Mix and match use of different iM applications with the same information**. A user can freely switch between any number of iM applications as applied to the same information (e.g., in the same folder structure).

<span style="font-family:Wingdings;mso-fareast-font-family:Wingdings;mso-bidi-font-family:
Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>**Groups work with the same information.** Friends, family members, team members can share and work with the same information(i.e., as shared<span style="mso-spacerun:yes"> </span> through Dropbox, Google Drive, OneDrive or some other cloud service) from different devices, different platforms with no need to coordinate or “turn take”.

# The (High-level) “How”

Note: This section provides developers with a high-level understanding for how itemMirror works. For step-by-step specifics on the use of itemMirror see <reference to tutorial>.

1.  An iM application, as initiated by the end-user, will typically begin by creating an iM object for the root-level folder in the user’s preferred cloud service.[<span class="MsoFootnoteReference"><span style="mso-special-character:footnote"><span class="MsoFootnoteReference"><span style="font-size:11.0pt;line-height:107%;
         font-family:&quot;Calibri&quot;,sans-serif;mso-ascii-theme-font:minor-latin;
         mso-fareast-font-family:Calibri;mso-fareast-theme-font:minor-latin;
         mso-hansi-theme-font:minor-latin;mso-bidi-font-family:&quot;Times New Roman&quot;;
         mso-bidi-theme-font:minor-bidi;mso-ansi-language:EN-US;mso-fareast-language:
         EN-US;mso-bidi-language:AR-SA">[2]</span></span></span></span>](#_ftn2)

In general, an instance of an iM object is created to _mirror_ the structure of a folder. The basic structure of a folder (or any grouping item) is a “noodle” – a node plus outgoing (one-directional) links (Figure <span style="mso-no-proof:yes">2</span>):

<span style="mso-no-proof:yes">![](itemMIrror%20for%20developers,%20the%20What,%20Why%20&%20How%20-%20Copy_files/image004.png)</span>

<a name="_Ref434817155">Figure</a> <span style="mso-bookmark:_Ref434817155"><span style="mso-no-proof:yes">2</span></span><span style="mso-bookmark:_Ref434817155"></span>. The basic noodle (node + outgoing links) representing the structure of a folder (or Web page or any grouping item).

Two or more links can point to the same node. The link of a node can even point back to itself (Figure <span style="mso-no-proof:yes">3</span>) In graph theory lingo this means that it is possible to realize a [_multi-digraph._](https://en.wikipedia.org/wiki/Multigraph)

**_Question_**_: What recent (in the last 25 years) thing do we now use every day has the structure of a multi-digraph?_

<span style="mso-no-proof:yes">![](itemMIrror%20for%20developers,%20the%20What,%20Why%20&%20How%20-%20Copy_files/image006.png)</span>

<a name="_Ref434817226">Figure</a> <span style="mso-bookmark:_Ref434817226"><span style="mso-no-proof:yes">3</span></span><span style="mso-bookmark:_Ref434817226"></span>. itemMirror can model the structure of<span style="mso-spacerun:yes"> </span> a multi-digraph (e.g., the Web) or any network in which links are directional (one-way) but where a node can be "linked to” from<span style="mso-spacerun:yes"> </span> any number of nodes (including itself) and where any number of links can have the same start and destination nodes.

**_Question_**_: What recent (in the last 25 years) thing do we now use every day has the structure of a multi-digraph?_

**_Answer_**_: The World Wide Web! Hyperlinks on the Web are directional (one-way). But a web page (as a node) can be pointed to by any number of hyperlinks. (The “Importance” measure of the_ [_PageRank algorithm_](https://en.wikipedia.org/wiki/PageRank) _is based upon a recursive assessment of in-links, for example.) Two or more of its links can point to the same page. One or more of its links can even point back to itself._

An application can use the methods available for an iM object to associate metadata at the node-level (i.e. for the node and its links) and for each of a node’s individual links.

As a “mirror” of a folder, an itemMirror instance, including its metadata, is persisted as an XML fragment according to a [XooML2 XML schema](https://github.com/KeepingFoundThingsFound/XooML). The itemMirror object for a folder is typically persisted in the XML of a simple “xooml2.xml” file contained within the folder itself. When the iM object is mirroring another kind of a grouping item, such as a “tag” in Evernote, an “album” in Facebook, a generic Web page or in other cases where a folder containment model may not apply, the XML fragment<span style="mso-spacerun:yes"> </span> for the grouping item is persisted in other ways – for example, in a MySQL database.<span style="mso-spacerun:yes"> </span> Manipulation of the grouping item and persistence of its iM mirror is determined by _drivers_ as described later in more detail.

In the parlance of iM (Figure <span style="mso-no-proof:yes">4</span>),

<span style="font-family:Wingdings;mso-fareast-font-family:Wingdings;mso-bidi-font-family:
Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>a link is an _association_

<span style="font-family:Wingdings;mso-fareast-font-family:Wingdings;mso-bidi-font-family:
Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>and the whole noodle (node + links) is often referred to as a _fragment_ (especially when considering the persistence of an itemMirror object as XML).

<span style="mso-no-proof:
yes">![](itemMIrror%20for%20developers,%20the%20What,%20Why%20&%20How%20-%20Copy_files/image008.png)</span>

<a name="_Ref434817375">Figure</a> <span style="mso-bookmark:_Ref434817375"><span style="mso-no-proof:yes">4</span></span><span style="mso-bookmark:_Ref434817375"></span>. A mapping of terms & concepts

## Drivers to handle grouping items, the xooml2 fragments that “mirror” these items and to synchronize (between item and its “mirror”)

Behind the scenes, iM drivers, working through cloud store APIs[<span class="MsoFootnoteReference"><span style="mso-special-character:footnote"><span class="MsoFootnoteReference"><span style="font-size:11.0pt;line-height:107%;
font-family:&quot;Calibri&quot;,sans-serif;mso-ascii-theme-font:minor-latin;mso-fareast-font-family:
Calibri;mso-fareast-theme-font:minor-latin;mso-hansi-theme-font:minor-latin;
mso-bidi-font-family:&quot;Times New Roman&quot;;mso-bidi-theme-font:minor-bidi;
mso-ansi-language:EN-US;mso-fareast-language:EN-US;mso-bidi-language:AR-SA">[3]</span></span></span></span>](#_ftn3), make the necessary translations of iM methods into underlying manipulations in a given store. (iM currently has drivers for Dropbox and Google Drive with more on the way for other cloud stores providers such as Box and Microsoft OneNote.) iM has methods, for example, for all basic “CRUD” operations, which -- as applied to the associations of an iM object – are translated through the API into file system operations in a store:

<span style="font-family:Wingdings;mso-fareast-font-family:Wingdings;mso-bidi-font-family:
Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>Open a file or subfolder of the folder.

<span style="font-family:Wingdings;mso-fareast-font-family:Wingdings;mso-bidi-font-family:
Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>Create a new file or subfolder under the folder,

<span style="font-family:Wingdings;mso-fareast-font-family:Wingdings;mso-bidi-font-family:
Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>Move a file or subfolder to an new parent folder,

<span style="font-family:Wingdings;mso-fareast-font-family:Wingdings;mso-bidi-font-family:
Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>Rename an existing file or subfolder of the folder

<span style="font-family:Wingdings;mso-fareast-font-family:Wingdings;mso-bidi-font-family:
Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>Delete an existing file or subfolder of the folder

Beyond providing for uniform access to basic file system operations, no matter the store or its supporting API, iM also provides two additional, critical features:

1.  **Metadata support.** iM has a customizable, extensible ability to associate metadata with a folder (or other grouping item) and each of its associations (e.g., representing links to files or subfolders within the folder).
2.  **Group support**. iM leverages the existing support for saving, syncing<span style="mso-spacerun:yes"> </span> and sharing of a store app (e.g., Dropbox, Google Drive) to provide seamless, shared access to folders and associated metadata by a group of people (e.g., members of a family working<span style="mso-spacerun:yes"> </span> on a family vacation, or members of a work team working on an important project).

Here’s a little more detail on each of these features.

## Metadata support.

iM supports the use of _metadata_ – “data about” – for a folder and its contents. Metadata is persisted as XML. iM provides for support of metadata in several ways:

<span style="font-family:Wingdings;mso-fareast-font-family:Wingdings;mso-bidi-font-family:
Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>Through the “get” and “set” of standard attributes that<span style="mso-spacerun:yes"> </span> are “built” into the [xooml2 schema](https://github.com/KeepingFoundThingsFound/XooML). iM has two standard attributes that developers can use in their applications:

<span style="font-family:&quot;Courier New&quot;;mso-fareast-font-family:&quot;Courier New&quot;"><span style="mso-list:Ignore">o<span style="font:7.0pt &quot;Times New Roman&quot;">  </span> </span></span>_displayName_ is set by default to be the name of the folder but this attribute can be set (setDisplayName) to have a value that is different than (or perhaps an elaboration of) the folder name.

Note: _displayName_ is a node-level attribute i.e., it applies to the folder as a whole. In the parlance of XML we refer to this as a _fragment-level_ attribute. The idea is the XML describing a given folder is a fragment of the whole picture. Fragments can be pieced together in different ways by different iM apps to form complete “dynamic documents”

<span style="font-family:&quot;Courier New&quot;;mso-fareast-font-family:&quot;Courier New&quot;"><span style="mso-list:Ignore">o<span style="font:7.0pt &quot;Times New Roman&quot;">  </span> </span></span>_displayText,_ in contrast to _displayName,_ is an not _fragment-level_ but rather _association-level._ Recall that the iM object for a folder mirrors its structure. The containment of a file or subfolder within a folder is mirrored as a<span style="mso-spacerun:yes"> </span> link, which is called an _association_ in the iM object model. The displayText for the association representing a folder’s containment of (link to) a file or subfolder is set by default, to be the name of the file or subfolder. But this can be set (_setAssociationDisplayText_) to have a longer, more descriptive value.

Note: The allowed length of a displayText string can be long (up to 20K characters) so that displayText can represent a paragraph or even a whole “page” of text for an association. An app can also elect to include basic markdown ([GitHub variety](https://guides.github.com/features/mastering-markdown/)) to express basic formatting (italics, bold, heading level, itemization and enumeration).

<span style="font-family:Wingdings;mso-fareast-font-family:Wingdings;mso-bidi-font-family:
Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>Through the “get” and “set” of namespace attributes. (See the [iM API](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html) and search on “namespace” for a full listing of supporting methods.) iM leverages the namespace convention. of XML. The namespace convention of XML is very useful and is currently unique to XML (e.g.,<span style="mso-spacerun:yes"> </span> not found in JSON). Using this support, an iM app can create one or more namespace elements at either of two levels (Figure <span style="mso-no-proof:yes">5</span>):

<span style="font-family:&quot;Courier New&quot;;mso-fareast-font-family:&quot;Courier New&quot;"><span style="mso-list:Ignore">o<span style="font:7.0pt &quot;Times New Roman&quot;">  </span> </span></span>_Fragment-level_ (node-level) to describe behavior or appearance for a folder (or other grouping item) overall.<span style="mso-spacerun:yes"> </span>

<span style="font-family:&quot;Courier New&quot;;mso-fareast-font-family:&quot;Courier New&quot;"><span style="mso-list:Ignore">o<span style="font:7.0pt &quot;Times New Roman&quot;">  </span> </span></span>_Association-level_ (link-level) to describe behavior or appearance of an association (e.g., representing a contained file or subfolder). For example, the _Picture Projector[<span class="MsoFootnoteReference"><span style="mso-special-character:footnote"><span class="MsoFootnoteReference">**<span style="font-size:11.0pt;line-height:107%;font-family:&quot;Calibri&quot;,sans-serif;
mso-ascii-theme-font:minor-latin;mso-fareast-font-family:Calibri;mso-fareast-theme-font:
minor-latin;mso-hansi-theme-font:minor-latin;mso-bidi-font-family:&quot;Times New Roman&quot;;
mso-bidi-theme-font:minor-bidi;mso-ansi-language:EN-US;mso-fareast-language:
EN-US;mso-bidi-language:AR-SA">[4]</span>**</span></span></span>](#_ftn4)_ creates association-level attributes to associate a picture (image) and display location with each of the subfolders of a folder.

Note: in the Xooml2 schema[<span class="MsoFootnoteReference"><span style="mso-special-character:footnote"><span class="MsoFootnoteReference"><span style="font-size:11.0pt;line-height:107%;
font-family:&quot;Calibri&quot;,sans-serif;mso-ascii-theme-font:minor-latin;mso-fareast-font-family:
Calibri;mso-fareast-theme-font:minor-latin;mso-hansi-theme-font:minor-latin;
mso-bidi-font-family:&quot;Times New Roman&quot;;mso-bidi-theme-font:minor-bidi;
mso-ansi-language:EN-US;mso-fareast-language:EN-US;mso-bidi-language:AR-SA">[5]</span></span></span></span>](#_ftn5) that is followed in the formatting of a folder’s metadata for persistence (as a text string stored in an<span style="mso-spacerun:yes"> </span> xml file or as the value in a database), namespace attributes are grouped together into _namespace elements_ at<span style="mso-spacerun:yes"> </span> both the fragment-level (i.e., as data representing the folder overall) and the level of each association (e.g., representing a file or subfolder).

Namespace elements for the folder overall (fragment-level) and for each individual association must be uniquely identified by a URI. Any text string will do as long as it is unique. A URL, for example, that points to your iM application should work just fine. As long as an iM app has a unique URI, this can be used to create a namespace element at both the fragment level and for each individual association. Within a namespace element, an iM app can add as many attributes as desired using names of its choosing without fear of conflict/collision with namespace attributes created by another iM app.

Internally, iM uses the URI in combination with attribute name to uniquely identify each namespace attribute in a two-step: 1\. Use the URI to access the namespace element;<span style="mso-spacerun:yes"> </span> 2\. Use the attribute name to “get” or “set” the value of a specific attribute. URIs are persisted in the XML “mirror” of a folder and its structure as assigned values of<span style="mso-spacerun:yes"> </span> _xmlns_ attributes[<span class="MsoFootnoteReference"><span style="mso-special-character:footnote"><span class="MsoFootnoteReference"><span style="font-size:11.0pt;line-height:107%;
font-family:&quot;Calibri&quot;,sans-serif;mso-ascii-theme-font:minor-latin;mso-fareast-font-family:
Calibri;mso-fareast-theme-font:minor-latin;mso-hansi-theme-font:minor-latin;
mso-bidi-font-family:&quot;Times New Roman&quot;;mso-bidi-theme-font:minor-bidi;
mso-ansi-language:EN-US;mso-fareast-language:EN-US;mso-bidi-language:AR-SA">[6]</span></span></span></span>](#_ftn6).

Note also:<span style="mso-spacerun:yes"> </span> <span style="mso-spacerun:yes"> </span>An iM app can create as many namespace elements as they want at both the level of a fragment and each of its associations. Again the only restriction is that namespace elements at both the fragment level and for each individual association must be uniquely identified by a URI. Why would an app wish to work with more than one namespace element for a fragment (i.e., representing folder-level metadata) or for a given association (e.g., representing a file or subfolder)? Normally an app wouldn’t. But one case where this can prove very useful is in a shared use of attributes for a given metadata standard such as that for [_iCalendar_](https://en.wikipedia.org/wiki/ICalendar)or [_Dublin Core_](https://en.wikipedia.org/wiki/Dublin_Core). The URI to identify the namespace for such a shared bundle of attributes will often be the path to an associated XML schema for the standard[<span class="MsoFootnoteReference"><span style="mso-special-character:
footnote"><span class="MsoFootnoteReference"><span style="font-size:11.0pt;line-height:107%;font-family:&quot;Calibri&quot;,sans-serif;
mso-ascii-theme-font:minor-latin;mso-fareast-font-family:Calibri;mso-fareast-theme-font:
minor-latin;mso-hansi-theme-font:minor-latin;mso-bidi-font-family:&quot;Times New Roman&quot;;
mso-bidi-theme-font:minor-bidi;mso-ansi-language:EN-US;mso-fareast-language:
EN-US;mso-bidi-language:AR-SA">[7]</span></span></span></span>](#_ftn7). A namespace element so identified can be used (read and written to) by not only the iM app that happens<span style="mso-spacerun:yes"> </span> to create the namespace element but by any other iM app that self-identifies as supporting (and understanding) the standard (and the meaning<span style="mso-spacerun:yes"> </span> and use of attributes defined under the standard).

<span style="mso-no-proof:
yes">![](itemMIrror%20for%20developers,%20the%20What,%20Why%20&%20How%20-%20Copy_files/image010.png)</span>

<a name="_Ref434826859">Figure</a> <span style="mso-bookmark:_Ref434826859"><span style="mso-no-proof:yes">5</span></span><span style="mso-bookmark:_Ref434826859"></span>. An iM object (e.g., representing a folder) can have app-specific metadata both at the fragment (node) level and for each individual association (where these may point to subfolders, files, web pages, folders elsewhere or nothing at all).

Finally, there is one other way in which iM supports the addition of a kind of metadata to enhance the description and behavior of a folder and this may be the most important feature of all:

<span style="font-family:Wingdings;mso-fareast-font-family:Wingdings;mso-bidi-font-family:
Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>Given construction of an iM object for a given folder, any iM app<span style="mso-spacerun:yes"> </span> can create one or more _phantom associations._ “Phantom”!!?? Why phantom? The answer is simple: Although an iM object will _always_ have an association for each file and subfolder in the folder it represents there are times when additional associations are good to create and have for a folder. An association is “phantom” in the sense that it does not correspond to a “real” file or subfolder of a folder. Phantom associations have at least three important uses:

<span style="font-family:&quot;Courier New&quot;;mso-fareast-font-family:&quot;Courier New&quot;"><span style="mso-list:Ignore">o<span style="font:7.0pt &quot;Times New Roman&quot;">  </span> </span></span>To include notes for a folder. The note is simply the _displayText_ of a phantom association. Paragraph-sized notes, as expressed in phantom associations, can take the place of a “readme.txt”.<span style="mso-spacerun:yes"> </span>

<span style="font-family:&quot;Courier New&quot;;mso-fareast-font-family:&quot;Courier New&quot;"><span style="mso-list:Ignore">o<span style="font:7.0pt &quot;Times New Roman&quot;">  </span> </span></span>To point to a web page.<span style="mso-spacerun:yes"> </span> As one special case of _createAssociation[<span class="MsoFootnoteReference"><span style="mso-special-character:footnote"><span class="MsoFootnoteReference">**<span style="font-size:11.0pt;line-height:107%;font-family:&quot;Calibri&quot;,sans-serif;
mso-ascii-theme-font:minor-latin;mso-fareast-font-family:Calibri;mso-fareast-theme-font:
minor-latin;mso-hansi-theme-font:minor-latin;mso-bidi-font-family:&quot;Times New Roman&quot;;
mso-bidi-theme-font:minor-bidi;mso-ansi-language:EN-US;mso-fareast-language:
EN-US;mso-bidi-language:AR-SA">[8]</span>**</span></span></span>](#_ftn8)_ an iM app can create a phantom association that points (through its _associatedItem_ attribute) to a web page. Now the _displayText_ for the association can be used in new and interesting ways. For example, a special kind of bookmarking iM app[<span class="MsoFootnoteReference"><span style="mso-special-character:footnote"><span class="MsoFootnoteReference"><span style="font-size:11.0pt;line-height:107%;
font-family:&quot;Calibri&quot;,sans-serif;mso-ascii-theme-font:minor-latin;mso-fareast-font-family:
Calibri;mso-fareast-theme-font:minor-latin;mso-hansi-theme-font:minor-latin;
mso-bidi-font-family:&quot;Times New Roman&quot;;mso-bidi-theme-font:minor-bidi;
mso-ansi-language:EN-US;mso-fareast-language:EN-US;mso-bidi-language:AR-SA">[9]</span></span></span></span>](#_ftn9) might extract selected text from an Web page and use as the _displayText_ for a new phantom association. The folder for which this phantom association is created is then a kind of tag. The _displayText_ provides a kind of label for the “bookmark” and might also be used to highlight a region of the web page when as opened through the URL of the _associatedItem_ of the association. Think of this as a “super annotation<span style="mso-spacerun:yes"> </span> system”!

<span style="font-family:&quot;Courier New&quot;;mso-fareast-font-family:&quot;Courier New&quot;"><span style="mso-list:Ignore">o<span style="font:7.0pt &quot;Times New Roman&quot;">  </span> </span></span>Perhaps the most important use for phantom associations is to cross-link from one folder to another folder that is “elsewhere” i.e., not a subfolder of the folder. The cross-linked folder might be somewhere else in the same store as the folder (represented by the iM object). Or the cross-linked folder can be in a completely differently store (i.e., the phantom association might cross-link a Dropbox folder to a folder in Google Drive). Phantom associations used in this manner can be a powerful means to accomplish a more meaningful integration of our information that is otherwise scattered in many different places (devices, services, applications, etc.).

Note: A cross-link phantom association of a folder can even point to the folder itself or to a subfolder in the folder (i.e., there can two or more associations pointing to a subfolder – one “real” as in truly representing the subfolder; the others phantom as additional links to the subfolder). In this regard, it can be seen that phantom associations can be used to create a _multi-digraph_ (as discussed in the previous section) in which folders are nodes and associations are links.

### Metadata as summarized in attribute<span style="mso-spacerun:yes"> </span> tables

The metadata that, across iM applications, is associated to a folder and its contents can be conveniently summarized in an attribute table such as Table <span style="mso-no-proof:yes">1</span>. A small set of common attributes such as _displayName_ (fragment-level) and _displayText_ (association-level) are “built into the XooML2 XML schema. Others<span style="mso-spacerun:yes"> </span> are added through the provision for additional namespaces whether for a metadata standard (e.g., iCalendar or Dublin Core) or specific to the needs of an individual application (e.g., [Picture Projector](https://github.com/KeepingFoundThingsFound/picture-projector)).

<a name="_Ref434828076">Table</a> <span style="mso-bookmark:_Ref434828076"><span style="mso-no-proof:yes">1</span></span><span style="mso-bookmark:_Ref434828076"></span>. An attribute table can summarize the metadata, at both the fragment- and association-level, that is used in common (by all apps), by apps supporting a metadata standard and that is specific to individual apps.

**Fragment**

 | 

**Association**

 |
| 

**Common (across apps)**

 | 

displayName

 | 

displayText

 |
| 

**iCalendar**

 | 

STATUS, DUE[<span class="MsoFootnoteReference"><span style="mso-special-character:footnote"><span class="MsoFootnoteReference"><span style="font-size:11.0pt;line-height:107%;
  font-family:&quot;Calibri&quot;,sans-serif;mso-ascii-theme-font:minor-latin;mso-fareast-font-family:
  Calibri;mso-fareast-theme-font:minor-latin;mso-hansi-theme-font:minor-latin;
  mso-bidi-font-family:&quot;Times New Roman&quot;;mso-bidi-theme-font:minor-bidi;
  mso-ansi-language:EN-US;mso-fareast-language:EN-US;mso-bidi-language:AR-SA">[10]</span></span></span></span>](#_ftn10)

 |
| 

**Dublin Core**

 | 

Title, Creator, Subject…

 |
| 

**Picture Projector**

 | 

startFolder

 | 

xPosition, yPosition, zPosition, associatedPicture

 |
| 

Another tool…

 |

## Group access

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

<give simple example<span style="mso-spacerun:yes"> </span> here>

iM uses XML in order to associate metadata with grouping items. iM metadata is customizable, shareable among applications, and works across OS-platforms via cloud storage services such as Dropbox or Google Drive.

Using metadata,

## The XooML2 schema

Stands for cross-tool markup language.

XooML1 (or just XooML) was for desktop Planz.<ref>

![](itemMIrror%20for%20developers,%20the%20What,%20Why%20&%20How%20-%20Copy_files/image012.jpg)

# Why?

The i_temMirror_ is a win for developers, storing app providers and end users:

<span style="font-family:Wingdings;
mso-fareast-font-family:Wingdings;mso-bidi-font-family:Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>**Developers** might use itemMirror drivers so that apps, written once, can work across a range of storing apps such as Dropbox, Google Drive, SkyDrive or even Facebook and Flickr.

<span style="font-family:Wingdings;
mso-fareast-font-family:Wingdings;mso-bidi-font-family:Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>**Storing app** **providers** might provide itemMirror drivers to encourage development to their platforms**.**

<span style="font-family:Wingdings;
mso-fareast-font-family:Wingdings;mso-bidi-font-family:Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>**End users** might freely switch between any number of “itemMirror apps”, applied to the same information. For example, users might switch between different apps to work with information relating to a project, as work moves from planning to execution to retrospective reporting and “story-telling”.

More important, SPAs work interchangeably with one another on the same information<span style="mso-spacerun:yes"> </span> with no need for central coordination. One user working on a Mac might view a folder structure as a fantasy map while another user working from a Windows might view the same structure as a tagging hierarchy used in an Evernote-like application.<span style="mso-spacerun:yes"> </span>

No more silos.

3-way win.

End users

App<span style="mso-spacerun:yes"> </span> developers

Cloud service providers.

Also for larger organizations with legacy data (e.g., in a COBOL database).

## The possibilities

Switch between & mix together different stores

device-local file systems (+Dropbox, SugarSynch, SkyDrive…)

mix in the stores for web services (e.g., Facebook through Graph API)

Extract structure as a thing we care about

<span style="mso-tab-count:1">               </span> in research

<span style="mso-tab-count:1">               </span> for everyday use

View and work with structure through any number of “surface” applications

## Same structure for future, present, ,past

Uses different tools for each “telling”.

Future tense

What do you want to do? What _will_ you do?

_tools for brainstorming, planning, making reservations._

(Extended) present tense

What do you need to do now?

_tools for time, task and to-do management._

Past tense

What happened? What did you do?

_tools to organize photographs, create reports, post for different audiences._

## By mirroring we might begin to separate…

<span style="mso-no-proof:yes">![](itemMIrror%20for%20developers,%20the%20What,%20Why%20&%20How%20-%20Copy_files/image014.png)</span>

## A Vision

One structure.

A large directed graph.

Used in many ways.

Labeling and placing.

Navigation and search

As a basis for caching and backup.

Through many tools.

Non-disruptive innovation

# Glossary

A few terms with simple definitions to make some important distinctions:

<span style="font-family:Symbol;mso-fareast-font-family:Symbol;mso-bidi-font-family:
Symbol"><span style="mso-list:Ignore">·<span style="font:7.0pt &quot;Times New Roman&quot;">        </span> </span></span>**_itemDriver._ **Given address for grouping item, e.g. _associatedItem,_ access and modifiy this item. Access to and modification of using API of storing application (e.g.,<span style="mso-spacerun:yes"> </span> Dropbox, Google Drive, OneDrive, etc.)

**_xoomlDriver._** Given address for xooml fragment that describes (“mirrors”) a grouping item, e.g. associatedXooMLFragment, get and set this fragment.

# Appendices

## Terms

Fragment, association, itemMirror object.

Node, link, noddle

Grouping item

## A longer “Why?”

### A manifesto: Take back our information!

In better world, our information – content and structure –

<span style="font-family:&quot;Arial&quot;,sans-serif;
mso-fareast-font-family:Arial"><span style="mso-list:Ignore">•<span style="font:7.0pt &quot;Times New Roman&quot;">      </span> </span></span>has an integrated, unified existence independent of any particular device or application.

<span style="font-family:&quot;Arial&quot;,sans-serif;
mso-fareast-font-family:Arial"><span style="mso-list:Ignore">•<span style="font:7.0pt &quot;Times New Roman&quot;">      </span> </span></span>Just as we use a diversity of tools for the tending of a physical garden, we might then apply a diversity of tools (“the right tool for the right job”) as we tend our growing gardens of information.

### The continual export/import of information is a cross we shouldn’t have to bear.

<span style="mso-no-proof:yes">![http://generic.pixmac.com/4/import-export-crossword-3d-icon-77149921.jpg](itemMIrror%20for%20developers,%20the%20What,%20Why%20&%20How%20-%20Copy_files/image015.jpg)</span>

#### Export/import is troublesome

#### Export/import is “lossy”

#### Structures in particular are distorted or left behind

#### And we’re left to wonder: Why must I choose?

“”_I prefer zotero when I'm browsing the net and searching for papers, but I prefer a fully dedicated program like mendeley for later editing and browsing my own collection_”. And, from another user on the same discussion board: “_I don't want to be locked into using just Mendeley or Zotero_”

#### The export/import model is a holdout from the days of desktop monoliths.

#### And what does export/import mean now when our information is everywhere on the Web?

#### Why can’t the applications come to our information instead of vice versa?

<span style="font-family:&quot;Arial&quot;,sans-serif;
mso-fareast-font-family:Arial"><span style="mso-list:Ignore">•<span style="font:7.0pt &quot;Times New Roman&quot;">      </span> </span></span>“application” as in “[the act of applying or laying on](http://en.wiktionary.org/wiki/application)”.<span style="mso-spacerun:yes"> </span>

<span style="font-family:&quot;Arial&quot;,sans-serif;
mso-fareast-font-family:Arial"><span style="mso-list:Ignore">•<span style="font:7.0pt &quot;Times New Roman&quot;">      </span> </span></span>We apply paint to a house; fertilizer to a garden.

<span style="font-family:&quot;Arial&quot;,sans-serif;
mso-fareast-font-family:Arial"><span style="mso-list:Ignore">•<span style="font:7.0pt &quot;Times New Roman&quot;">      </span> </span></span>Let the application be a thing we apply to our information rather than a thing we to which we “submit”.

### But how?

<span style="font-family:&quot;Arial&quot;,sans-serif;
mso-fareast-font-family:Arial"><span style="mso-list:Ignore">•<span style="font:7.0pt &quot;Times New Roman&quot;">      </span> </span></span>Wait for a new operating system to unify everything? Cairo? WinFS?

<span style="font-family:&quot;Arial&quot;,sans-serif;
mso-fareast-font-family:Arial"><span style="mso-list:Ignore">•<span style="font:7.0pt &quot;Times New Roman&quot;">      </span> </span></span>How quaint. Not in a Web-widened world.

<span style="font-family:&quot;Arial&quot;,sans-serif;
mso-fareast-font-family:Arial"><span style="mso-list:Ignore">•<span style="font:7.0pt &quot;Times New Roman&quot;">      </span> </span></span>Wait for a new standard?

<span style="font-family:&quot;Arial&quot;,sans-serif;
mso-fareast-font-family:Arial"><span style="mso-list:Ignore">•<span style="font:7.0pt &quot;Times New Roman&quot;">      </span> </span></span>How long?....

<span style="font-family:&quot;Arial&quot;,sans-serif;
mso-fareast-font-family:Arial"><span style="mso-list:Ignore">•<span style="font:7.0pt &quot;Times New Roman&quot;">      </span> </span></span>Move all our information to a “vault” or a single store like Google Drive?

<span style="font-family:&quot;Arial&quot;,sans-serif;
mso-fareast-font-family:Arial"><span style="mso-list:Ignore">•<span style="font:7.0pt &quot;Times New Roman&quot;">      </span> </span></span>These are just another application.

### Take back our information even as we leave it where it is.

### Step 1\. Leave the information where it is (for now):

<span style="mso-no-proof:yes">![](itemMIrror%20for%20developers,%20the%20What,%20Why%20&%20How%20-%20Copy_files/image017.png)</span>

### **Step 2\.** Model the structure of this information using _itemMirror_ objects.

a. itemMIrror objects all support the same methods on the front-end but, on the back-end, these methods work with drivers specific to a given “storing” application and its API.

b. These drivers provide read/write access to information structures that are otherwise “siloed” in the application

### **Step 3\.** Now other applications working exclusively through these itemMirror objects might provide complementary ways of working with the information structures:

<span style="mso-no-proof:yes">![](itemMIrror%20for%20developers,%20the%20What,%20Why%20&%20How%20-%20Copy_files/image019.png)</span>

### **Step 4\.** itemMirror objects persist their “mirrors” of structure in synchronized XML fragments according to a “XooML” schema.

<span style="mso-no-proof:yes">![](itemMIrror%20for%20developers,%20the%20What,%20Why%20&%20How%20-%20Copy_files/image021.jpg)</span>

## Objects persist their “mirrors” in synchronized XML fragments according to a “XooML” schema

<span style="mso-no-proof:yes">![](itemMIrror%20for%20developers,%20the%20What,%20Why%20&%20How%20-%20Copy_files/image023.png)</span>

## **XooML2**

“XooML” pronounced as in _“zoom’l”_

Web version of XooML (1)

Cross (**X**)-t**oo**l **M**ark-up **L**anguage

Fragments of metadata, one per URI.

Each fragment represents a node and its links.

Fragments collectively define a directed graph (a _multidigraph)._

Tools knit fragments together on-demand (“lazily”) to create a coherent view (a “document”)

We need a unit of structure that is…

<span style="font-family:&quot;Arial&quot;,sans-serif;
mso-fareast-font-family:Arial"><span style="mso-list:Ignore">•<span style="font:7.0pt &quot;Times New Roman&quot;">      </span> </span></span>Modular

<span style="font-family:&quot;Arial&quot;,sans-serif;
mso-fareast-font-family:Arial"><span style="mso-list:Ignore">•<span style="font:7.0pt &quot;Times New Roman&quot;">      </span> </span></span>Work on the part (the unit) separate from the whole.

<span style="font-family:&quot;Arial&quot;,sans-serif;
mso-fareast-font-family:Arial"><span style="mso-list:Ignore">•<span style="font:7.0pt &quot;Times New Roman&quot;">      </span> </span></span>Small

<span style="font-family:&quot;Arial&quot;,sans-serif;
mso-fareast-font-family:Arial"><span style="mso-list:Ignore">•<span style="font:7.0pt &quot;Times New Roman&quot;">      </span> </span></span>As small as possible. For speed

<span style="font-family:&quot;Arial&quot;,sans-serif;
mso-fareast-font-family:Arial"><span style="mso-list:Ignore">•<span style="font:7.0pt &quot;Times New Roman&quot;">      </span> </span></span>Well-defined

<span style="font-family:&quot;Arial&quot;,sans-serif;
mso-fareast-font-family:Arial"><span style="mso-list:Ignore">•<span style="font:7.0pt &quot;Times New Roman&quot;">      </span> </span></span>You and I should agree.

<span style="font-family:&quot;Arial&quot;,sans-serif;
mso-fareast-font-family:Arial"><span style="mso-list:Ignore">•<span style="font:7.0pt &quot;Times New Roman&quot;">      </span> </span></span>Fully-expressive in aggregate

Units combine to form the whole

### Requirements

Growing room for any number of tools

to persist tool-specific settings as attributes.

No risk of confusion or collision between the attributes used by different tools.

### The metadata schema…

Is _modular_ – one “fragment” of metadata per grouping item.

Abstracts _common attributes_ and a _basic structure_ of links.

Allows for _representation_ of tool-specific information that may also influence a user’s perception of structure.

this information is kept in sub-elements identified by namespace declaration (e.g., _xmlns=_[_http_](http://kftf.ischool.washington.edu/xmlns/planz)[_://_](http://kftf.ischool.washington.edu/xmlns/planz)[_kftf.ischool.washington.edu/xmlns/planz_](http://kftf.ischool.washington.edu/xmlns/planz)).

## Drivers

### itemDriver

<span style="font-family:&quot;Arial&quot;,sans-serif;
mso-fareast-font-family:Arial"><span style="mso-list:Ignore">•<span style="font:7.0pt &quot;Times New Roman&quot;">      </span> </span></span>Responsible for creating, reading, deleting, and updating items.

### xoomlDriver

<span style="font-family:&quot;Arial&quot;,sans-serif;
mso-fareast-font-family:Arial"><span style="mso-list:Ignore">•<span style="font:7.0pt &quot;Times New Roman&quot;">      </span> </span></span>Responsible for creating, reading, deleting, and updating XooML fragments to storage.

### syncDriver

## More on the grouping item?

The _grouping item_ is a kind of information item whose primary purpose is to group together and provide access to other information items. Folders, tags, “section tabs “ and “pages”(for Microsoft Outlook), “albums” and “groups”<span style="mso-spacerun:yes"> </span> (for Facebook) and “notebooks” as defined (differently) in several applications are each examples of grouping items.

Alternatively, any information item such as an email or a file or a web page can be regarded as a grouping item. When we do so, we consider the item primarily for its function to represent and provide quick, easy access to other information items (including other grouping items). An ordinary web page, for example, has its own content but also, via its hyperlinks, provides ready access to other Web pages and their content.<span style="mso-spacerun:yes"> </span>

Grouping items are called by different names in different information management applications. Evernote, for example, provides for “notebooks”, “notebook stacks” and “tags”. Microsoft OneNote, an alternate note-taking application, provides for “notebooks”, “section groups”, “sections”, “pages” and “sub-pages”.<span style="mso-spacerun:yes"> </span> A file system like that used in Microsoft Windows or on the Macintosh provides for directories or “folders”. Even indexing and search utilities such as Lucene[<sup><span style="mso-special-character:footnote"><sup><span style="font-size:11.0pt;line-height:107%;font-family:&quot;Calibri&quot;,sans-serif;
mso-ascii-theme-font:minor-latin;mso-fareast-font-family:Calibri;mso-fareast-theme-font:
minor-latin;mso-hansi-theme-font:minor-latin;mso-bidi-font-family:&quot;Times New Roman&quot;;
mso-bidi-theme-font:minor-bidi;mso-ansi-language:EN-US;mso-fareast-language:
EN-US;mso-bidi-language:AR-SA">[11]</span></sup></span></sup>](#_ftn11) can be seen to create a kind of grouping item in the form of a term + links to documents in which the term has been found or to which the term is otherwise associated.

Grouping items differ from one another in many respects such as the manner of their creation and the manner of and restrictions in their use. For example, folders are created by people (except, of course, for all the other folders that are created by desktop applications in the course of their installation and use). Index terms and their lists of associated documents, on the other hand, are created by an indexing utility (though people can exert indirect control over the indexing process through choices made with respect to indexing components such as the word stemmer and the word separator).<span style="mso-spacerun:yes"> </span>

Notwithstanding these and other notable differences, all grouping items share the following features in common:

<span style="font-family:Wingdings;mso-fareast-font-family:
Wingdings;mso-bidi-font-family:Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>A basic “noodle” structure (see Figure 1) consisting of a node + outgoing links.

<span style="font-family:Wingdings;mso-fareast-font-family:
Wingdings;mso-bidi-font-family:Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>Links point “directly” (i.e., via an address such as a URI that is quickly and unambiguously resolved) to other information items including, when the application allows, to other grouping items. For example, a folder points to its subfolders and files. An Evernote tag points to other Evernote tags and to notes that have been “tagged” by the tag.

<span style="font-family:Wingdings;mso-fareast-font-family:
Wingdings;mso-bidi-font-family:Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>The grouping item is addressable by one or more URIs. Through these URIs the node of a grouping item can, in turn be addressed by other grouping items.

<span style="font-family:Wingdings;mso-fareast-font-family:
Wingdings;mso-bidi-font-family:Wingdings"><span style="mso-list:Ignore">Ø<span style="font:7.0pt &quot;Times New Roman&quot;"> </span> </span></span>The grouping item often has a name or a label by which it is represented in displays..

<span style="mso-no-proof:yes">![](itemMIrror%20for%20developers,%20the%20What,%20Why%20&%20How%20-%20Copy_files/image025.png)</span>

<a name="_Ref364062510">**Figure** </a><span style="mso-bookmark:_Ref364062510">**<span style="mso-no-proof:yes">6</span>**</span><span style="mso-bookmark:_Ref364062510"></span>**. The explicit structure of a grouping item is a "noodle" (node + outgoing links).**

The grouping item. Only a decade ago, the demise of folders was seen as imminent[<span class="MsoFootnoteReference"><span style="mso-special-character:footnote"><span class="MsoFootnoteReference"><span style="font-size:11.0pt;line-height:107%;
font-family:&quot;Calibri&quot;,sans-serif;mso-ascii-theme-font:minor-latin;mso-fareast-font-family:
Calibri;mso-fareast-theme-font:minor-latin;mso-hansi-theme-font:minor-latin;
mso-bidi-font-family:&quot;Times New Roman&quot;;mso-bidi-theme-font:minor-bidi;
mso-ansi-language:EN-US;mso-fareast-language:EN-US;mso-bidi-language:AR-SA">[12]</span></span></span></span>](#_ftn12).<span style="mso-spacerun:yes"> </span> Not so! Instead the folder model i.e., the semantics of folders, has made the journey from desktop to the web as manifest in all the major cloud services. Gmail which once was strongly tag-based (“labels”) now provides support for folder organization Though each of these services realizes “folders” in different ways they each support essentially the same semantics for folders (e.g., move a folder and all of its content moves too).

For example, a folder structure as shared through a cloud services such as Dropbox can serve as a useful kind of scaffolding or structure for single-page (web) applications. One way to do this is through the itemMirror platform as this was described in the “Taking Back Our Information Series” of<span style="mso-spacerun:yes"> </span> Chapter 8, Part 2 of this “The Future of Personal Information Management” series (“Transforming Technologies to Manage Our Information)[<span class="MsoFootnoteReference"><span style="mso-special-character:footnote"><span class="MsoFootnoteReference"><span style="font-size:11.0pt;line-height:107%;
font-family:&quot;Calibri&quot;,sans-serif;mso-ascii-theme-font:minor-latin;mso-fareast-font-family:
Calibri;mso-fareast-theme-font:minor-latin;mso-hansi-theme-font:minor-latin;
mso-bidi-font-family:&quot;Times New Roman&quot;;mso-bidi-theme-font:minor-bidi;
mso-ansi-language:EN-US;mso-fareast-language:EN-US;mso-bidi-language:AR-SA">[13]</span></span></span></span>](#_ftn13) itemMirror<span style="mso-spacerun:yes"> </span> that can then leverage the cloud service’s support for sharing. ItemMirror also provides the means to associate metadata with a folder and its “links” i.e., to files, subfolders and “notes” (called “phantom associations” in the itemMirror object model).

Given drivers to work with supported APIs, iM can work with a much wider range of grouping items such as, for example,<span style="mso-spacerun:yes"> </span> “albums” and “groups” in FaceBook or “notebooks” and “tags” in Evernote. Drivers could even target a standard web page as a grouping item (e.g., where the page “groups” together a set of links pointing to other web pages).

## Different structuring constructs

| 

**Application**

 | 

**Structuring**

 |
| 

Outlook

 | 

Folders

 |
| 

OneNote

 | 

Notebooks, Sections (top), Pages (right-hand)

 |
| 

Evernote

 | 

Notebooks, Tags (in a hierarchy).

 |
| 

Remember The Milk

 | 

Lists, Tags

 |
| 

facebook

 | 

Groups, Albums, FriendLists, …

 |

</div>

<div style="mso-element:footnote-list">

* * *

<div style="mso-element:footnote" id="ftn1">

[<span class="MsoFootnoteReference"><span style="mso-special-character:
footnote"><span class="MsoFootnoteReference"><span style="font-size:10.0pt;line-height:107%;font-family:&quot;Calibri&quot;,sans-serif;
mso-ascii-theme-font:minor-latin;mso-fareast-font-family:Calibri;mso-fareast-theme-font:
minor-latin;mso-hansi-theme-font:minor-latin;mso-bidi-font-family:&quot;Times New Roman&quot;;
mso-bidi-theme-font:minor-bidi;mso-ansi-language:EN-US;mso-fareast-language:
EN-US;mso-bidi-language:AR-SA">[1]</span></span></span></span>](#_ftnref1) See the “Grouping Item” section of the Appendix for more on grouping items as a generalization of folders, tags, “section tabs”, “notebooks” , etc.

</div>

<div style="mso-element:footnote" id="ftn2">

[<span class="MsoFootnoteReference"><span style="mso-special-character:
footnote"><span class="MsoFootnoteReference"><span style="font-size:10.0pt;line-height:107%;font-family:&quot;Calibri&quot;,sans-serif;
mso-ascii-theme-font:minor-latin;mso-fareast-font-family:Calibri;mso-fareast-theme-font:
minor-latin;mso-hansi-theme-font:minor-latin;mso-bidi-font-family:&quot;Times New Roman&quot;;
mso-bidi-theme-font:minor-bidi;mso-ansi-language:EN-US;mso-fareast-language:
EN-US;mso-bidi-language:AR-SA">[2]</span></span></span></span>](#_ftnref2) iM currently has drivers to support Dropbox and Google Drive with drivers to support additional services (e.g. MS OneDrive) on the way.

</div>

<div style="mso-element:footnote" id="ftn3">

[<span class="MsoFootnoteReference"><span style="mso-special-character:
footnote"><span class="MsoFootnoteReference"><span style="font-size:10.0pt;line-height:107%;font-family:&quot;Calibri&quot;,sans-serif;
mso-ascii-theme-font:minor-latin;mso-fareast-font-family:Calibri;mso-fareast-theme-font:
minor-latin;mso-hansi-theme-font:minor-latin;mso-bidi-font-family:&quot;Times New Roman&quot;;
mso-bidi-theme-font:minor-bidi;mso-ansi-language:EN-US;mso-fareast-language:
EN-US;mso-bidi-language:AR-SA">[3]</span></span></span></span>](#_ftnref3) APIs for manipulation of the information in a store as supported through Dropox, Google Drive, OneDrive, Box, Win32, “Win64” or even FaceBook. In principle, given basic API support and<span style="mso-spacerun:yes"> </span> drivers with an API , itemMirror can work with your information no matter where it is stored.

</div>

<div style="mso-element:footnote" id="ftn4">

[<span class="MsoFootnoteReference"><span style="mso-special-character:
footnote"><span class="MsoFootnoteReference"><span style="font-size:10.0pt;line-height:107%;font-family:&quot;Calibri&quot;,sans-serif;
mso-ascii-theme-font:minor-latin;mso-fareast-font-family:Calibri;mso-fareast-theme-font:
minor-latin;mso-hansi-theme-font:minor-latin;mso-bidi-font-family:&quot;Times New Roman&quot;;
mso-bidi-theme-font:minor-bidi;mso-ansi-language:EN-US;mso-fareast-language:
EN-US;mso-bidi-language:AR-SA">[4]</span></span></span></span>](#_ftnref4) [https://keepingfoundthingsfound.com/itemmirror/#/](https://keepingfoundthingsfound.com/itemmirror/#/). See also [https://github.com/KeepingFoundThingsFound/picture-projector](https://github.com/KeepingFoundThingsFound/picture-projector).

</div>

<div style="mso-element:footnote" id="ftn5">

[<span class="MsoFootnoteReference"><span style="mso-special-character:
footnote"><span class="MsoFootnoteReference"><span style="font-size:10.0pt;line-height:107%;font-family:&quot;Calibri&quot;,sans-serif;
mso-ascii-theme-font:minor-latin;mso-fareast-font-family:Calibri;mso-fareast-theme-font:
minor-latin;mso-hansi-theme-font:minor-latin;mso-bidi-font-family:&quot;Times New Roman&quot;;
mso-bidi-theme-font:minor-bidi;mso-ansi-language:EN-US;mso-fareast-language:
EN-US;mso-bidi-language:AR-SA">[5]</span></span></span></span>](#_ftnref5) See [https://github.com/KeepingFoundThingsFound/XooML](https://github.com/KeepingFoundThingsFound/XooML).

</div>

<div style="mso-element:footnote" id="ftn6">

[<span class="MsoFootnoteReference"><span style="mso-special-character:
footnote"><span class="MsoFootnoteReference"><span style="font-size:10.0pt;line-height:107%;font-family:&quot;Calibri&quot;,sans-serif;
mso-ascii-theme-font:minor-latin;mso-fareast-font-family:Calibri;mso-fareast-theme-font:
minor-latin;mso-hansi-theme-font:minor-latin;mso-bidi-font-family:&quot;Times New Roman&quot;;
mso-bidi-theme-font:minor-bidi;mso-ansi-language:EN-US;mso-fareast-language:
EN-US;mso-bidi-language:AR-SA">[6]</span></span></span></span>](#_ftnref6) See [http://www.w3schools.com/xml/xml_namespaces.asp](http://www.w3schools.com/xml/xml_namespaces.asp).

</div>

<div style="mso-element:footnote" id="ftn7">

[<span class="MsoFootnoteReference"><span style="mso-special-character:
footnote"><span class="MsoFootnoteReference"><span style="font-size:10.0pt;line-height:107%;font-family:&quot;Calibri&quot;,sans-serif;
mso-ascii-theme-font:minor-latin;mso-fareast-font-family:Calibri;mso-fareast-theme-font:
minor-latin;mso-hansi-theme-font:minor-latin;mso-bidi-font-family:&quot;Times New Roman&quot;;
mso-bidi-theme-font:minor-bidi;mso-ansi-language:EN-US;mso-fareast-language:
EN-US;mso-bidi-language:AR-SA">[7]</span></span></span></span>](#_ftnref7) For example,[http://docs.oasis-open.org/ws-calendar/ws-calendar-spec/v1.0/cs01/xsd/iCalendar.xsd](http://docs.oasis-open.org/ws-calendar/ws-calendar-spec/v1.0/cs01/xsd/iCalendar.xsd).

</div>

<div style="mso-element:footnote" id="ftn8">

[<span class="MsoFootnoteReference"><span style="mso-special-character:
footnote"><span class="MsoFootnoteReference"><span style="font-size:10.0pt;line-height:107%;font-family:&quot;Calibri&quot;,sans-serif;
mso-ascii-theme-font:minor-latin;mso-fareast-font-family:Calibri;mso-fareast-theme-font:
minor-latin;mso-hansi-theme-font:minor-latin;mso-bidi-font-family:&quot;Times New Roman&quot;;
mso-bidi-theme-font:minor-bidi;mso-ansi-language:EN-US;mso-fareast-language:
EN-US;mso-bidi-language:AR-SA">[8]</span></span></span></span>](#_ftnref8) See “How” section below or see [http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html).

</div>

<div style="mso-element:footnote" id="ftn9">

[<span class="MsoFootnoteReference"><span style="mso-special-character:footnote"><span class="MsoFootnoteReference"><span style="font-size:11.0pt;line-height:107%;
font-family:&quot;Calibri&quot;,sans-serif;mso-ascii-theme-font:minor-latin;mso-fareast-font-family:
Calibri;mso-fareast-theme-font:minor-latin;mso-hansi-theme-font:minor-latin;
mso-bidi-font-family:&quot;Times New Roman&quot;;mso-bidi-theme-font:minor-bidi;
mso-ansi-language:EN-US;mso-fareast-language:EN-US;mso-bidi-language:AR-SA">[9]</span></span></span></span>](#_ftnref9) <span style="font-size:9.0pt;font-family:&quot;ACaslonPro-Regular&quot;,serif;mso-bidi-font-family:
ACaslonPro-Regular;color:black">See, for example, Knitter (</span><span style="font-size:9.0pt;font-family:&quot;ACaslonPro-Regular&quot;,serif;mso-bidi-font-family:
ACaslonPro-Regular;color:#0066E6">https://chrome.google.com/webstore/search/knitter?hl=en-US</span><span style="font-size:9.0pt;font-family:&quot;ACaslonPro-Regular&quot;,serif;mso-bidi-font-family:
ACaslonPro-Regular;color:black">;</span> <span style="font-size:9.0pt;
font-family:&quot;ACaslonPro-Regular&quot;,serif;mso-bidi-font-family:ACaslonPro-Regular;
color:#0066E6">https://www.</span>

<span style="font-size:
9.0pt;font-family:&quot;ACaslonPro-Regular&quot;,serif;mso-bidi-font-family:ACaslonPro-Regular;
color:#0066E6">youtube.com/watch?v=zpE95b_J8oE</span><span style="font-size:
9.0pt;font-family:&quot;ACaslonPro-Regular&quot;,serif;mso-bidi-font-family:ACaslonPro-Regular;
color:black">;) and Tagether (</span><span style="font-size:9.0pt;font-family:
&quot;ACaslonPro-Regular&quot;,serif;mso-bidi-font-family:ACaslonPro-Regular;color:#0066E6">https://chrome.google.com/webstore/search/tagether?</span>

<span style="font-size:9.0pt;font-family:&quot;ACaslonPro-Regular&quot;,serif;
mso-bidi-font-family:ACaslonPro-Regular;color:#0066E6">hl=en-US</span><span style="font-size:9.0pt;font-family:&quot;ACaslonPro-Regular&quot;,serif;mso-bidi-font-family:
ACaslonPro-Regular;color:black">;</span> <span style="font-size:9.0pt;
font-family:&quot;ACaslonPro-Regular&quot;,serif;mso-bidi-font-family:ACaslonPro-Regular;
color:#0066E6">https://www.youtube.com/watch?v=THtEvolyGh8</span><span style="font-size:9.0pt;font-family:&quot;ACaslonPro-Regular&quot;,serif;mso-bidi-font-family:
ACaslonPro-Regular;color:black">).</span>

</div>

<div style="mso-element:footnote" id="ftn10">

[<span class="MsoFootnoteReference"><span style="mso-special-character:
footnote"><span class="MsoFootnoteReference"><span style="font-size:10.0pt;line-height:107%;font-family:&quot;Calibri&quot;,sans-serif;
mso-ascii-theme-font:minor-latin;mso-fareast-font-family:Calibri;mso-fareast-theme-font:
minor-latin;mso-hansi-theme-font:minor-latin;mso-bidi-font-family:&quot;Times New Roman&quot;;
mso-bidi-theme-font:minor-bidi;mso-ansi-language:EN-US;mso-fareast-language:
EN-US;mso-bidi-language:AR-SA">[10]</span></span></span></span>](#_ftnref10) “To Do”s are considered to be associations.

</div>

<div style="mso-element:footnote" id="ftn11">

[<span class="MsoFootnoteReference"><span style="mso-special-character:
footnote"><span class="MsoFootnoteReference"><span style="font-size:10.0pt;line-height:107%;font-family:&quot;Calibri&quot;,sans-serif;
mso-ascii-theme-font:minor-latin;mso-fareast-font-family:Calibri;mso-fareast-theme-font:
minor-latin;mso-hansi-theme-font:minor-latin;mso-bidi-font-family:&quot;Times New Roman&quot;;
mso-bidi-theme-font:minor-bidi;mso-ansi-language:EN-US;mso-fareast-language:
EN-US;mso-bidi-language:AR-SA">[11]</span></span></span></span>](#_ftnref11) [http://lucene.apache.org/](http://lucene.apache.org/).

</div>

<div style="mso-element:footnote" id="ftn12">

[<span class="MsoFootnoteReference"><span style="mso-special-character:
footnote"><span class="MsoFootnoteReference"><span style="font-size:10.0pt;line-height:107%;font-family:&quot;Calibri&quot;,sans-serif;
mso-ascii-theme-font:minor-latin;mso-fareast-font-family:Calibri;mso-fareast-theme-font:
minor-latin;mso-hansi-theme-font:minor-latin;mso-bidi-font-family:&quot;Times New Roman&quot;;
mso-bidi-theme-font:minor-bidi;mso-ansi-language:EN-US;mso-fareast-language:
EN-US;mso-bidi-language:AR-SA">[12]</span></span></span></span>](#_ftnref12) See for example, <span style="mso-bidi-font-family:Arial">(Christopher & Faden, 2005; Economist, 2005)</span>.

</div>

<div style="mso-element:footnote" id="ftn13">

[<span class="MsoFootnoteReference"><span style="mso-special-character:
footnote"><span class="MsoFootnoteReference"><span style="font-size:10.0pt;line-height:107%;font-family:&quot;Calibri&quot;,sans-serif;
mso-ascii-theme-font:minor-latin;mso-fareast-font-family:Calibri;mso-fareast-theme-font:
minor-latin;mso-hansi-theme-font:minor-latin;mso-bidi-font-family:&quot;Times New Roman&quot;;
mso-bidi-theme-font:minor-bidi;mso-ansi-language:EN-US;mso-fareast-language:
EN-US;mso-bidi-language:AR-SA">[13]</span></span></span></span>](#_ftnref13) See also [https://keepingfoundthingsfound.com/itemmirror/#/](https://keepingfoundthingsfound.com/itemmirror/#/); [https://github.com/KeepingFoundThingsFound/itemMirror](https://github.com/KeepingFoundThingsFound/itemMirror) and [http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html](http://keepingfoundthingsfound.github.io/itemMirror/classes/ItemMirror.html).

</div>

</div>