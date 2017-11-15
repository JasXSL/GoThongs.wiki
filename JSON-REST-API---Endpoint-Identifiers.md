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


