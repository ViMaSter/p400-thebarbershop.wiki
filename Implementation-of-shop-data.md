1. Open [the following uasset](http://i.vimaster.de/2015-07-22_20-36-53.png).
2. Modify the table:  
  a. [Add a new item](http://i.vimaster.de/2015-07-22_20-41-53.mp4)  
  b. [Modify or reorder (an) existing item(s)](http://i.vimaster.de/2015-07-22_20-44-20.mp4)  
  c. [Remove an item](http://i.vimaster.de/2015-07-22_20-46-25.mp4)

Row explanation:

| Row Name  | Equipment ID  | Type  | Name  | Icon  | Cost |
| --------------- | ----------------- | -------- | -------- | ------- | ----- |
| For internal purposes only - keep it the same as Equipment ID for easier management.  | Unique identifier - does **not** modify the order in which the items are displayed (see 2.b. for more info about that)  | The type represents the tab, under which this item is listed in the store  | The name of this item  | An (already imported) file, that represents this item visually - leaving it blank, will make it fall back to [this image](http://i.vimaster.de/2015-07-22_21-07-52.png)  | The money required to buy this item |
  
### P.F.A.Q.
("Possibly Frequently Asked Questions". Yeah, I just made that up...)

**My changes are not visible!**  
Changes in the file, require the file to be saved and __the game (not the whole editor) to be restarted__ in order to be applied ingame. If an asterisk follows the file, there are still unsaved changes. Hit _File->Save_ or _Ctrl+S_ to save and restart the game.

**The shop claims, I've already bought an item I _just_ added!**  
[Remove your local the save files](http://i.vimaster.de/2015-07-22_21-03-20.png). Items are identified by their **Equipment ID**. Alternatively, modify this to something you've never used, if you don't want to loose other progress. (I.e. when testing a bug.)