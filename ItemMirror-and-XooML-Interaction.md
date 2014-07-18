# syncDriver
The syncDriver works with the xoomlDriver & itemDriver to insure that the XooML fragment (“xooml2.xml”) reflects the “reality” of the actual contents of the grouping item (“Folder A”)

<img src="https://www.dropbox.com/s/7ng8761iehwvmif/syncDriver.png?dl=1" alt="SyncDriver Diagram" style="width: 200px;"/>
## ItemMirror.sync
1. Via xooMLDriver, create internal object from XooML fragment (e.g.  “XooML2.xml” file).
2. Via itemMirror driver, create internal object representing actual contents of grouping item (e.g. “Folder A”)
3. If discrepancy  then correct the object for the XooML fragment & persist back  using xoomlDriver (e.g., to save file “xooml2.xml”). Also generate  a new value for GUIDGeneratedOnLastWrite in  this fragment. 
4. Otherwise, do nothing  (XooML  fragment  is in sync already). 

![SyncDriver](https://www.dropbox.com/s/7ng8761iehwvmif/syncDriver.png?dl=1)