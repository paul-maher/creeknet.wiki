The configuration options for the creekNet project are held in a configuration file managed by the CreekNetCfg class. The default configuration file is called creeknetcfg.json. It holds a description of the sensors, and a section for global options to control the behaviour. A typical config file looks like:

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

Within the sensors, the entries are defined as:
* "id": Text field containing the 1-Wire device ID of this sensor
* description": Text field containg the description of the sensor. This will appear as the column header in the CSV files
* "xfactor": String factor for adjusting/normalising sensor readings. Not currently used
* "yoffset": String factor for adjusting/normalising  sensor readings. Not currently used
* "exportToMazi": False if you don't want this sensor reading written to MAZI. Otherwise the name of the Sensor to invoke. 
* "colour": String value, ideally the colour of the cable tie on the sensor to aid identification
* "enabled": String value "True" or "False"  to enable or disable the sensor

Within the parameters section the values are:

* "delay": Number of seconds between sensor readings
* "gcuid": Name of this sensor, appears as part of the name of the CSV file
* "title": Text description of this sensor. _Not currently used_
* "lat": Text value of latitude of this sensor. _Not currently used_
* "long": Text value of longditude of this sensor. _Not currently used_
* "maziServerAddress": IP address of the MAZI portal server 
* "traceLevel": Level of entries to be written to the trace file


