The configuration options for the creekNet pjoject are held in a configuration file managed by the CreekNetCfg class. The default configuration file is called creeknetcfg.json. It holds a description of the sensors, and a section for global options to control the behaviour. A typical config file looks like:

    {
      "sensors": [
        {
            "id":"031722a500ff",
            "description":"2M-Depth",
            "xfactor":"1",
            "yoffset":"0",
            "exportToMazi":"False",
            "colour":"Red",
            "enabled":"True"
        },
        {
            "id":"03172232f7ff",
            "description":"12M-Depth",
            "xfactor":"1",
            "yoffset":"0",
            "exportToMazi":"False",
            "colour":"Yellow",
            "enabled":"True"
        },
        {
            "id":"0317243210ff",
            "description":"15M-Depth",
            "xfactor":"1",
            "yoffset":"0",
            "exportToMazi":"creeknet5",
            "colour":"Green",
            "enabled":"False"
        }
    ],
    "parameters": {
        "delay":"60",
        "gcuid":"GCU001",
        "title":"Creeknet - River",
        "lat":"-0.456",
        "long":"41.45346",
        "maziServerAddress":"192.168.1.118",
        "traceLevel":"Warning"
    }

