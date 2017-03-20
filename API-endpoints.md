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
