### Scaling temperature measurements
Not all DS18B20s are created equally.  Some read a litlle bit higher or lower than others. The creeknetcfg.json files allow the setting of scaling parameters to adjust the scaling (x factor) and y-offset. This is not currently implemented but could enhance the accuracy if one of the sensors is out of calibration.

### Health reporting
The temperature sensors will fail eventually given the hostile environment they are exposed to. A nice enhancement might be to have the creekNet software report back sensor failure proactively, perhaps through email.

### Additional sensors
Currently only 1-Wire sensors are supported. The breakout board has lots of available space to allow addition of other types of sensors, e.g. I2C or analog.

### Self configuring
Its fiddly and error prone to set up the creeknetcfg.json file for the first time. A possible enhancment woulf be to have a utility to query the 1-Wire bus, prompt for other settings and produce the configuration file automatically.

### Monitoring the collector
Its not clear at this stage how the Pi and the associated electronics will survive the rigours of a harsh environmnet. It may be worth adding a low cost humidity and temperature sensor to the inside the collector unit and have it report (perhaps by email?) of excessive values.