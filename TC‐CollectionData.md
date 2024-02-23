For cases such as this in CompanionData:
```
-- Chuck
[46426]={1, 3, { {"Bag of Fishing Treasures", "Crocolisks in the City fishing daily", "1.1"} } },
```
The structure is as follows:
```
-- Pet name
[SpellID]={Binding, Obtain, Miscellaneous}
```
Binding rules are as follows:
|Integer|Definition|
|-|-|
|1|Bind on Pickup|
|2|Bind on Equip|
|3|Bind on Account|
|4|No definition|

Obtain rules are as follows:
|Integer|Definition|
|-|-|
|1|Vendor|
|2|Quest|
|3|Drop|
|4|Craft|
|5|Achievement|
|7|Unknown|