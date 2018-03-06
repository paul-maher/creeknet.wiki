The software use a Python class CreekTracer to append entries to a trace file, by default this is trace/creeknettrace.log. The tracing level is defined in the configuration file, for example:

    "parameters": {
        "delay":"60",
        "gcuid":"GCU001",
        "title":"Creeknet - River",
        "lat":"-0.456",
        "long":"41.45346",
        "maziServerAddress":"192.168.1.118",
        "traceLevel":"Warning"
    }


The trace level can be one of Error, Warning, Info, Debug with increasing levels of verbosity. The tracing level is read form the config file on each iteration of checking the sensors, so for example if the 'delay'is set to 300, it will take up to 300 seconds before the new logging level will take effect.


