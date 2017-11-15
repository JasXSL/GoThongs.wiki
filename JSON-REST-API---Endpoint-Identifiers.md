Endpoint identifiers are the various request types you can make to the API.

## GetAssetData
* Description: Returns information about data types.
* Permissions: None
* Target: Array or single entry of UUIDs if player, otherwise asset IDs.

**Data:**

|name|type|required|Description|
|---|---|---|---|
| fields | object | yes | A [data fetch object](JSON%20REST%20API%20-%20Data%20Fetch%20Object) explaining what data you want about each asset |

**Response:**
Resource objects with the data you specified.




## SetGeneric
* Description: Modified some simple parameters that don't need permissions.
* Permissions: None
* Target: A single or an array of SL UUIDs

**Data:**

|name|type|required|Description|
|---|---|---|---|
| add_gold | integer | no | An integer specifying how much gold to add or subtract from a player, represented in copper. So 10 = 1 silver, 100 = 1 gold etc. |

**Response:**

|name|type|Description|
|---|---|---|
| add_gold | integer | If gold was successfully modified, this will be the value you specified when making the call |

