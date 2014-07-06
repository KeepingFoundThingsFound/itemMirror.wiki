The sync driver works together with the item driver and the XooML driver to ensure that produced XooML fragments reflect the reality of the content contained within that grouping item. Syncing is a very important operation for ItemMirror, because it handles the complications and edge cases of mirroring content internally, and only exposes the save and refresh methods to users.

# The synchronization process

## Loading the XooML
Using the fragment driver, the XooML fragment is loaded and turned into an internal javascript object. Fragment driver, for the purposes of syncing only gives back an array of the GUIDs for a grouping item.

## Loading the items
Next, using the item driver, the actual items within the grouping container are loaded for comparison. For instance, using dropbox as the storage platform, a request is made through item driver, which then calls the dropbox API, and finally delivers back the actual files contained within the grouping item.

## Checking for differences
With the representation of the structure (XooML), and the actual content (dropbox) both loaded, we then make adjustments to the XooML and the items so that they both reflect the same thing. Phantom associations are ignored, because they exist only within the XooML.

There are two types of discrepancies:

1. Associations in XooML with non existing local items. Handled by removing the associations
2. Local items within the grouping item that don't have corresponding associations. Handled by creating new associations.

# How it's utilized within ItemMirror

## Saving
Sync will be called first, and if anything changes at all for the fragment then it will get a new GUID. The save can also fail if the GUIDs don't match between the itemMirror's GUID, and the actual XooML fragment's GUID. This can occur if for instance, another Item Mirror application interacts with the XooML fragment while it's syncing. Lastly upon success, generate new GUIDs for both the itemMirror object, as well as the XooML fragment.

## Refreshing
Sync will be called, just as it is for save, so that any differences are handled. Failure can also occur just as in save. If the function succeeds though, it will then reconstruct the itemMirror object from the XooML fragment, wiping *any* changes that were made to it before the refresh.