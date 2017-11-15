These are asset types supported by GetAssetData. Linkage allows you to set the field as an object to get a related object.


### User

| Field | Type | Linkage | Description |
|---|---|---|---|
| id | integer | | User's GoThongs ID |
| charkey | string | | The user's SL UUID |
| gold | integer | | Character gold represented in copper |
| flags | integer | | Character flags. 0x1 = Claimed starter thong. 0x2 = Audio muted. |
| active_thong | integer | user_thong | ID of user's active user_thong asset |
| land | integer | land | ID of the land asset the user is currently at on the world map. |
| quest | integer | quest | ID of the quest asset the user is currently on. |
| quest_data | array | | An object of {data:(var)data_set_by_quest_developer, cell_data:[[(int)cell_completed, (int)cell_deaths, (int)cell_kills]]} cell_data contains an array of arrays representing each cell in the quest |
| completed_quests | array | quest | Array of quest asset ids for quests the user has completed |
| coop_partner | integer | user | ID of the user asset for the host of the user's party. Can be the user themselves. |
| languages | integer | | A bitwise combination of languages known. |
| essence | integer | | Amount of essence the user has |
| difficulty | integer | | Difficulty between 0 and 4 |
| thongsmiths_available | array | thong | An array of thong asset IDs of thongs available for crafting today |
| thongsmiths_last_gen | integer | | A timestamp of when the thongsmiths were last generated on the user |
| weapon_scale | float | | A float representing the scale of the user's weapon |
| weapon_mainhand_offset | string | | A vector string of the weapon main hand position offset for the user. |
| weapon_back_mainhand_offset | string | | A vector string of the weapon main hand position offset while sheathed for the user. |
| weapon_offhand_offset | string | | A vector string of the weapon offhand position offset for the user. |
| weapon_back_offhand_offset | string | | A vector string of the weapon offhand position offset while sheathed for the user. |
| weapon_mainhand_offset_rot | string | | A rotation string of the weapon main hand offset for the user. |
| weapon_back_mainhand_offset_rot | string | | A rotation string of the weapon main hand offset while sheathed for the user. |
| weapon_offhand_offset_rot | string | | A rotation string of the weapon offhand offset for the user. |
| weapon_back_offhand_offset_rot | string | | A rotation string of the weapon offhand offset while sheathed for the user. |
| reagents_common | integer | | Nr Common Manaflower held by the user |
| reagents_uncommon | integer | | Nr Shimmering Eggs held by the user |
| reagents_rare | integer | | Nr Infused Tentacles held by the user |
| reagents_epic | integer | | Nr Thuul Crystals held by the user |
| active_book | integer | book | id of the book asset last read by the user |
| created | integer | | A unix timestamp of when the user signed up |
| updated | string | | A string timestamp of when the user was last updated |
| inventory | array | user_thong | An array of user_thong IDs of all thongs the user has in their inventory |
| weapons | array | user_weapon | An array of user_weapon IDs of all weapons the user has unlocked |
| books_read | array | book | An array of book asset IDs of all books the user has read |
| party | array | user | An array of user asset IDs of the users in the user's party |
| dotr_quests | array | dotr_quest | An array of dotr_quest IDs of the user's currently active Defenders of the Realm quests. |
| enchants | array | user_enchant | An array of user_enchant IDs of the users held enchants |




### Thong

| Field | Type | Linkage | Description |
|---|---|---|---|
| id | integer | | A unique ID for the class |
| name | string | | Name of the class |
| flags | integer | | Bitwise combination of 0x1 = public, 0x2 = deleted, 0x8 = no_weapons, 0x10 = no_thongsmith |
| rarity | float | | A float representation of how common it is. 100 common, 25 is uncommon, 5 rare, 1 very rare and 0 legendary |
| abil0 | integer | spell | An ID of a spell asset in the bottom slot (button 5) |
| abil1 | integer | spell | An ID of a spell asset in the first slot (button 1) |
| abil2 | integer | spell | An ID of a spell asset in the second slot (button 2) |
| abil3 | integer | spell | An ID of a spell asset in the third slot (button 3) |
| abil4 | integer | spell | An ID of a spell asset in the fourth slot (button 4) |
| image | string |  | A URL or file name to the thong icon. |
| texture | string |  | A second life texture key of the icon above. |
| gcd | float |  | The global cooldown of the class. |
| description | string | | Class description |
| creator | integer | | GoT ID of the creator of the class |
| mod | integer | | ID of the mod of the class |
| default_weapon | integer | weapon | ID of a weapon asset this class starts with |

