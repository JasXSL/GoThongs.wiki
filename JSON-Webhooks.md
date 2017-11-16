The JSON webhooks are used to allow GoThongs to fetch data directly from your webserver (or LSL HTTP_IN). Start by setting the URL to your front controller into the JSON Webhook field in the mod editor. Don't forget to hit save. Also make a note of your JSON key. This key is used both for Webhooks and the REST API.

When editing an asset which supports this feature (such as books), you'll have a checkbox with "Fetch from URL using JSON". Checking this will attempt a JSON fetch whenever this asset is loaded for a user. If it fails, it will use the normal data from the asset, so make sure you set up a decent default asset to use if your server goes down.

When a user tries to access an asset with JSON fetch enabled, a request is sent to your server:
<pre>
Content-Cype: application/json
Got-Mod-Token: <your JSON key>
POST:
{
  data:[
    {
      id : (key)sl_uuid,
      type : (str)asset_type,
      asset_id : (int)asset_unique_id
    },
    ...
  ]
}
</pre>

Note that POST data is just JSON, making it easier to read the POST data in LSL, but harder in other languages. In PHP you can use `$post = json_decode(file_get_contents('php://input'), true);`

If the request was to an LSL HTTP IN server (agni.secondlife.com), it will add the key "Got-Mod-Token" to the JSON data instead, since LSL's implementation of HTTP is limited to only its own headers and the very minimum standard headers.

The GoT server expects a response using Content-Type: application/json with a JSON object as such:
<pre>
{
  errors : (array)errors,
  notices : (array)notices,
  data : [{id:(int)id, data:(var)response}]
}
</pre>

## Libraries

| Name | Language | Description |
|---|---|---|
| [GoThongs API LSL](https://github.com/JasXSL/GoThongs-API-LSL) | lsl | Official XOBJ-based library allowing you to make requests and use webhooks by simply using scripts in Second Life |
| [GoThongs Dev PHP](https://github.com/JasXSL/GoThongs-Dev-PHP) | PHP | Official library by JasX |

## Supported Asset Types
See [Asset Types](JSON-Webhooks-|-Supported-Asset-Types)
