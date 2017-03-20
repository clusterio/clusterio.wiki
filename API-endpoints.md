All API endpoints are subject to change.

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
