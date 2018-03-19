### Scaling temperature measurements
Not all DS18B20s are created equally.  Some read a litlle bit higher or lower than others. The creeknetcfg.json files allow the setting of scaling parameters to adjust the scaling (x factor) and y-offset. This is not currently implemented but could enhance the accuracy if one of the sensors is out of calibration.

### Health reporting
The temperature sensors will fail eventually given the hostile environment they are exposed to. A nice enhancement might be to have the creekNet software report back sensor failure proactively, perhaps through email.
