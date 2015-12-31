To store config data on a monster in your level. You use `$[[task,data]]`. Here's a reference

Task | Args | Description
--- | --- | ---
(int)any | (var)data | Sets monster LocalConf data. Look at a monster LocalConf script INI_DATA to see the list of items you can set.
"SC" | script1, script2... | Requests scripts to be fetched from the root prim of the current cell. Works for assets as well.
"ID" | mixed | Sets an ID and data to be used to raise got Level monster events.
"PR" | prim1, prim2... | Requests prims to be fetched from the root prim of the current cell.


Monster INI_DATA

Nr. | Type | Description
--- | --- | ---
0 | int | Bitwise combination of monster runtime flags to init with. See below for monster runtime flags.
1 | float | Speed of monster.
2 | float | Monster melee hit range.
3 | float | Attack speed of melee attacks.
4 | float | Damage of melee hits
5 | float | Monster free roaming range.
6 | int | Max HP 
7 | float | Aggro range (default 15)
8 | key | Aggro lost sound UUID
9 | key | Damaged sound UUID
10 | key | Melee attack sound UUID
11 | key | Death sound UUID
12 | key | Icon texture UUID
13 | str | Rape pack name. Usually the monster uses it's own name, but this can be used to override.

Monster runtime flags

Name | Dec.Nr | Description
--- | --- | ---
Monster$RF_IMMOBILE | 1 | Makes monster unable to move, can still rotate.
Monster$RF_PACIFIED | 2 | Monster will not use melee attacks but can aggro.
Monster$RF_NOROT | 4 | Monster will not rotate
Monster$RF_NOAGGRO | 8 | Monster will not aggro any new players
Monster$RF_FREEZE_AGGRO | 16 | Monster will not change aggro target until this is unset.
Monster$RF_NO_DEATH | 32 | Monster will raise an event on death instead of removing itself.
Monster$RF_INVUL | 64 | Monster is invulnerable.
Monster$RF_NO_TARGET | 128 | Monster cannot be targeted.
Monster$RF_NO_SPELLS | 256 | Monster cannot cast spells.

472 = Dummy monster flags for events
