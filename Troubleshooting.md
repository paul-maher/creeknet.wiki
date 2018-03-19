If the creeknet data collector is not working, the first thing to do is increase the tracing level to the maximum level, so edit the file creeknetcfg.json and set 

    "traceLevel":"Debug"

On the next iteration of the software checking the sensor readings it will start to write additional information into the file 'trace/creektracelog.txt'. Review these entries and this will be the best clue as to what is going wrong. 

In addition, in the breakout board there are three LEDs. The green LED will flash every second while the software is in a waiting state. It will stay on constantly while the sensors are being read. If there is an error reading one or more of the sensors then the orange LED will be illuminated and will stay on. If there is an error will all of the sensors (i.e. they all return zero values) the red LED will come on and stay on. These events should be recorded in the trace file.

In the event of errors from the sensors, check the electrical connections to the external connector box. The sensors are all wired in parallel so if necessary power off the Pi and use a multi-meter to check the continuity. 

If one of the sensors appears to be consistently returning a zero or error value it may need to be replaced (they are not really designed for salt-water so they will fail eventually). Look in the creeknetcfg.json file and identify (from the column name) the sensor that is failing. You will see an entry like:

    xxxx
