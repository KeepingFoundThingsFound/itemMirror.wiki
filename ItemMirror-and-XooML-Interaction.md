# [SyncDriver](https://github.com/KeepingFoundThingsFound/itemMirror/wiki/Sync-Driver)
The syncDriver works with the xoomlDriver & itemDriver to insure that the XooML fragment (“xooml2.xml”) reflects the “reality” of the actual contents of the grouping item (“Folder A”)


![SyncDriver](https://www.dropbox.com/s/7ng8761iehwvmif/syncDriver.png?dl=1)


# ItemMirror.sync
1. Via xooMLDriver, create internal object from XooML fragment (e.g.  “XooML2.xml” file).
2. Via itemMirror driver, create internal object representing actual contents of grouping item (e.g. “Folder A”)
3. If discrepancy  then correct the object for the XooML fragment & persist back  using xoomlDriver (e.g., to save file “xooml2.xml”). Also generate  a new value for GUIDGeneratedOnLastWrite in  this fragment. 
4. Otherwise, do nothing  (XooML  fragment  is in sync already). 

# ItemMirror.save
1. Call ItemMirror.sync If changes must be made to XooML  fragment in the course of syncing  then it will get a new GUID for GUIDGeneratedOnLastWrite. 
2. Fail, returning error, if there is mismatch between GUIDGeneratedOnLastWrite  of XooML fragment (as obtained via xoomlDriver) and the itemMirror object’s own value for GUIDGeneratedOnLastWrite. Failure can occur because of .sync or because some other itemMIrror application has prompted change in the GUIDGeneratedOnLastWrite of the fragment (e.g. via .sync as prompted by New or .refresh or .save or via .save).
3. With success, generate new GUID for GUIDGeneratedOnLastWrite in both fragment  and object.


![SyncDriver](https://www.dropbox.com/s/54fgpazv9udh0yh/itemMirror.save.png?dl=1)


# ItemMirror.refresh / New itemMirror
(actions  are essentially the same both when  creating a new itemMirror or refreshing an existing  itemMIrror object).

1. Call itemMirror.sync (or equivalent for New) – this to insure that the XooML fragment (xxoml2.xml) is current with respect to contents of the grouping item (e.g. “Folder A”).
2. If changes must be made to XooML  fragment in the course of syncing  then it will get a  new GUID for GUIDGeneratedOnLastWrite. 
3. The itemMirror object is then created (or re-created) based upon the XooML fragment. Any changes in the (existing) itemMIrror object are lost.


![SyncDriver](https://www.dropbox.com/s/6yihh8tg77pxw8h/itemMirror.refresh.png?dl=1)


# Other Methods that Involve a Storage API

- .createAssociation
- .deleteAssociation
- .moveAssociation
- .renameAssociationOfLocalItem
- .upgradeAssociation
- .downgradeAssociation

Each works with the appropriate drivers (item, xooml, sync). In the case of .createAssociation, drivers can be specified or can default to the drivers of the itemMirror object. 
Drivers for .deleteAssoociation are specified by the association (to be deleted). 
Details for .moveAssociation still need to be worked in the case where an association “crosses boundaries” from one storing  application (and its drivers) to another storing application.

## .createAssociation
1. .save  &mdash; to insure that any existing changes in the itemMirror object can be saved out to the XooML  fragment. Fail if .save fails. Note that .save  forces .sync to insure that XooML fragment is in sync  with  actual  contents of grouping item.
2. If non-phantom then:
    1. Call itemDriver to actually create new localItem (e.g. file or subfolder).
    2. .refresh (including  private use of .sync) both to update XooML fragment and then to update itemMirror object.
3 Return  GUID for new association (if successful).

## .deleteAssociation
1. .save  &mdash; to insure that any existing changes in the itemMirror object can be saved out to the XooML  fragment. Fail if .save fails. Note that .save  forces .sync to insure that XooML fragment is in sync  with  actual  contents of grouping item.
2. If non-phantom then:
   1. Call itemDriver to actually delete localItem (e.g. file or subfolder).
   2 .refresh (including  private use of .sync) both to update XooML fragment and then to update itemMirror object.
3. ?Return  GUID for deleted association? 

## .renameAssociationOfLocalItem
1. .save &mdash; to insure that any existing changes in the itemMirror object can be saved out to the XooML  fragment. Fail if .save fails. Note that .save  forces .sync to insure that XooML fragment is in sync  with  actual  contents of grouping item.
2. Call itemDriver to actually rename local item (e.g. file or subfolder). 
3. Make corresponding change in the .localItem value of association and then apply special private method, “nosyncWriteToXoomlFragment”. 
    1. This method works just as the .save method works (failing if “guidGeneratedAsOfLastWrite” doesn’t  match between itemMirror object and XooML2.xml fragment). If failure then application must (eventually) issue a .refresh for the itemMirror object involved (with option first to do some data recovery) but…
    2. No application of  .sync – method. (Note that if .sync were applied as part of an ordinary .save the .save method would fail, i.e. sync would detect and fix discrepancy  between item and  XooML fragment resulting in a new GuidGeneratedAsofLastWrite for the XooML fragment  which  would not match the corresponding value  in the itemMirror  object. And then, with subsequent application of .refresh, namespace attribute information for association would be lost.
4. .refresh (including  private use of .sync) both to update XooML fragment and then to update itemMirror object. 
This is housekeeping to insure that item changes are fully reflected in the XooML fragment and the itemMirror object.
5. ?Return GUID? This doesn’t need to change.

## .moveAssociation

1. .save &mdash; applied to both source and destination objects. Move fails if either  .save fails.
2. If non-phantom then call itemDriver to actually move localItem (e.g. file or subfolder).
3. Whether phantom or not, move the association from the source to the destination itemMirror object
    1. esp. to preserve namespace attribute information (there actually isn’t a need to re-issue its GUID id).
    2. For both source and destination itemMirror objects apply special private method, “nosyncWriteToXoomlFragment”. 
        1. This method works just as the .save method works (failing if “guidGeneratedAsOfLastWrite” doesn’t  match between itemMirror object and XooML2.xml fragment. If either fails, application must (eventually) issue a .refresh for objects involved (with option first to do some data recovery) but…
        2. No application of  .sync – method. (Note that if .sync were applied as part of an ordinary .save the .save method would fail in the case where the .move involved a non-phantom  association, i.e. sync would detect and fix discrepancy  between item and  XooML fragment resulting in a new GuidGeneratedAsofLastWrite for the XooML fragment  which  would not match the corresponding value  in the itemMirror  object. And then, with subsequent application of .refresh, namespace attribute information for association would be lost.
4. If non-phantom then .refresh (including  private use of .sync) on both source and destination objects.  
    1. This is to insure that changes made through itemDriver to item are fully reflected in the XooML fragment and the application’s itemMirror object.
5.?Return GUID of association. (should be the same).

## .upgradeAssociation / downgradeAssociation
1. Make sure that association type is appropriate (Phantom for upgrade, Non-Phantom for downgrade). Fail if mismatch
    - Additionally, fail if the subfolder is non-empty and a downgrade is attempted (we should *never* delete a user's files).
2. .save &mdash to insure that any existing changes in the itemMirror object can be saved out to the XooML fragment. Fail if .save fails.
3. Create / destroy the item 
    - If upgrade: call the itemDriver to create a new subfolder
    - If downgrade: call the itemDriver to delete the subfolder
4. .refresh &mdash updating the XooML fragment and itemMirror object
5. Return the GUID?
   - *Note*: not too sure about this, at this point in time.
   - Should the GUID change if it's representing the same thing? I'm leaning towards yes
   - If it does change, then I think it should be returned.