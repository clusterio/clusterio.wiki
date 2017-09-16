All API endpoints are subject to change.

## POST /api/editSlaveMeta

    {slaveID: "681845632", password: "???", meta: {}}

Allows you to attach metadata to slaves. Just like slaves, this is a temporary store and will be reset when the server is rebooted but you can get its contents with /api/slaves.

slaveID is expected to be the unique ID of the slave as sepcified in the instanceconfig. You can also get this ID from GET /api/slaves.

To access this endpoint you will also have to post the slaves rcon password. The only way of getting this password is by checking the slaves instanceconfig, this is for security reasons. Upon successful authentication, the meta object provided will be merged with the slaves meta object, new keys taking priority. The merge happens using the [deepmerge](https://www.npmjs.com/package/deepmerge) package, see it for examples and testsets.

## GET /api/slaves

Returns JSON object of slaves connected since last master reboot.

    {
      "681845632": {
        "time":"1489763768923",
        "rconPort":"31141",
        "rconPassword":"hidden",
        "serverPort":"44464",
        "unique":"681845632",
        "publicIP":"46.101.6.137",
        "mods":[
          {
            "modName":"clusterio_1.1.0.zip",
            "hash":"18e2f7e402d716e3dd1c1458b7fab2d0bb29eccf"
          }
        ],
        "playerCount":"0",
        "mac":"02:42:51:bd:43:de"
      }
    }

## GET /api/inventory

Returns number of items in Clusterio inventory.

    [
      {
        "name":"steel-plate",
        "count":1594404,
      },
      {"name":"science-pack-2","count":108672},
      {"name":"green-wire","count":"36"},
    ]

## GET /api/inventoryAsObject

    {"space-science-pack":760,"small-lamp":204,"steel-plate":5256,"plastic-bar":5234563,"copper-plate":22,"radar":70,"lab":42,"sulfuric-acid":2278}

Returns number of items in Clusterio inventory.

    [
      {
        "name":"steel-plate",
        "count":1594404,
        "_id":"F5wIdk2J2O5Jfp64"
      },
      {"name":"science-pack-2","count":108672,"_id":"HkKc8AFK9INvlxnD"},
      {"name":"green-wire","count":"36","_id":"HoIHkVMIMSMXlfPW"},
    ]

## POST /api/place

Adds items to master inventory.

    {"name":"science-pack-2","count":12}

Returns "success" even if it somehow fails.

## POST /api/remove

Removes items from master inventory

    {"name":"electronic-circuit","count":190}

Returns "failure" if it fails.

Returns request.body on success

## POST /api/getStats

    {slaveID: string, fromTime: Date.now()-86400000, toTime, Date}

Returns big hunks of JSON production data between unix timestamps for a specified slave. slaveID is required, fromTime and toTime can be omitted. If omitted, they will default to last 24 hours.

Returns array that looks something like

    [
      {
        slaveID: 1231293,
        data: [
          {...},
          {...},
        ]
      }
    ]

## POST /api/setSignal

API for sending combinator signals to master

## POST /api/readSignal

API for reading combinator signals from master.

    {"since":UNIXTIMESTAMP}
