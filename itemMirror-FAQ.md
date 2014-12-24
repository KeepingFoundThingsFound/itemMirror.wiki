# What is ItemMirror?

ItemMirror is a way to "take back" the information that we have scattered throughout the web. There are many places that information can be stored online: Dropbox, Google Drive, Sky Drive, Evernote, and countless others that are popping up. We use these services to store a variety of information. The problem is that using these services together is a hassle. The more scattered our information becomes, the more difficult it becomes to organize it. More problematic is that the _way_ that the information is stored isn't always the same. Files, databases and URLs are all valid ways to store and organize information, but don't quite work in tandem with one another.

ItemMirror is designed as a library that gives users the ability to interact with their information, without worrying about _where_ or _how_ that information is stored. It's also designed so that it can use different information platforms together. This means you could interact with information in Google Drive and Dropbox without any issues at all.

# What is an "Item"?

An "item" in ItemMirror could be one of three different associations:

1. Association: The most basic type of association.
2. Phantom Association: Like a regular association, but instead of being an association, it's a link to an association. It's a lot like a desktop shortcut, it's just a pointer to the real association.
3. Grouping Item: This is an association that contains other items. The most common type of grouping item is a folder, but ItemMirror is designed to be flexible enough to allow for other representations of groups.