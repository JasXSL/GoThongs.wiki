To store config data on a monster in your level. You use $[[task,data]]. Here's a reference

Task | Args | Description
--- | --- | ---
(int)any | (var)data | Sets monster LocalConf data. Look at a monster LocalConf script INI_DATA to see the list of items you can set.
"SC" | (arr)scriptNames | Requests scripts to be fetched from the root prim of the current cell. Works for assets as well.
"ID" | mixed | Sets an ID and data to be used to raise got Level monster events.