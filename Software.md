The software for the creekNet project is written in Python and uses existing Python libraries where possible. The philosophy is to build a suite a python classes that can be combined simply together to produce generic data collection units. 

The Python classes are as follows:

### W1TemperatureSensorArray
This class manages an array of DS18B20 1-wire temperature sensors. It uses an existing 1-wire library called 'W1ThermSensor' and extend the library to support more flexible configuration and logging. This class will illuminate the activity (green) LED while working. If on of the sensors reading returns an error it will illuminate the warning (orange) LED. If all the sensors return error values it will illuminate the error (red) LED.

### CreekTracer
Add entries to a trace file to monitor and diagnose creekNet activity. Entries are logged as DEBUG, INFO, WARNING or ERROR according the severity and the logging level is controlled via the creekNet configuration file.

### ValueLogger
Append a series of values ot a creekNet data log file. These are typically held in CSV format and roll over at the end of each day.

### CreekNetCfg
Manages the creekNet configuration file. the file is held in a JSON format and this class abstracts the detail of the operation of the creekNet program and the definition of the sensors. 

### LedArray
Manages an array of status indicators on the Raspberry Pi breakout board. These are green for activity, orange for a warning status and red for an error status. These are signed as quick indicators and will reflact issues being written to the creekNet tracing file.

###LedArray
This simple class control the activity (green), warning (orange) and error (red) LEDs mounted on the breakout board. 

