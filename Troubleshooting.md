### Tracefile
If the creeknet data collector is not working, the first thing to do is increase the tracing level to the maximum level, so edit the file creeknetcfg.json and set 

    "traceLevel":"Debug"

On the next iteration of the software checking the sensor readings it will start to write additional information into the file 'trace/creeknettrace.log'. Review these entries and this will be the best clue as to what is going wrong. 

### LEDs
In addition, in the breakout board there are three LEDs. The green LED will flash every second while the software is in a waiting state. It will stay on constantly while the sensors are being read. If there is an error reading one or more of the sensors then the orange LED will be illuminated and will stay on. If there is an error will all of the sensors (i.e. they all return zero values) the red LED will come on and stay on. These events should be recorded in the trace file.

### Replacing a sensor
In the event of errors from the sensors, check the electrical connections to the external connector box. The sensors are all wired in parallel so if necessary power off the Pi and use a multi-meter to check the continuity. 

If one of the sensors appears to be consistently returning a zero or error value it may need to be replaced (they are not really designed for salt-water so they will fail eventually). Look in the creeknetcfg.json file and identify (from the column name) the sensor that is failing. You will see an entry like:

    "colour":"Blue/Green",

This is the colour of the zip ties on the end of the sensor which should help you identify which sensor to replace. When the new sensor is installed, use the 

   w1thermsensor ls

command to identify the hardware id of the new sensor and paste that into the creeknetcfg.json file. Check the log files to confirm this has resolved the issue.

### Setting the software to run manually
Run the command 'sudo crontab -e' and add a '#' character to comment out the line as follows:

    #@reboot sudo python3 /home/pi/development/1wtemp/creeknet.py

Then reboot. To run the software manually use:

    cd /home/pi/development/1wtemp
    python3 creeknet.py

Once the diagnostic phase is over, remove the '#' character and reboot again. Once the reboot is completed you should see the green LED start to flash at 1Hz. This confirms the software is running.

### Missing w1thermsensor command
If this command is not present after you have intalled the Adafruit libraries it may mean your Pi is not up to date. To update it use the commands:

    sudo apt-get update
    sudo apt-get upgrade

And then reinstall the libraries using:

    sudo apt-get install python3-w1thermsensor

### Corrupted SD Card
The first real-world diagnosis turned out to be caused by a corrupted SD card. As the Pi would not boot, the resolution consisted of swapping out first the Pi, then the SD card to determine root cause. Working live on the data collection site was not easy - so for production systems it might be appropriate to have a portable HDMI screen that you can plug into the collector to see what is being output. This would have helped in this particular case. 

### Sensor reporting N/A or nonsense value. 
As sensors fail, they will start to report N/A in the log files. Empirically it seems that the 15M sensors are more prone to failure. They may also report 85.0 degrees which is another indicator of failure. Sometimes they fail slowly so sporadically report N/A or 85.0. The resolution appears only to be to replace them. 

We have also seen evidence of a gradually fading sensor reporting values down to -50 rather than reporting NA or 85.0.

### Gradual degradation

Over time the sensors, or other components will inevitably fail and give intermittent readings which will look like this

    26/11/2018,11:27:38,7.12,7.00,7.62,6.50,8.06
    26/11/2018,11:28:42,7.19,7.06,7.62,6.50,8.06
    26/11/2018,11:29:46,7.06,7.06,7.62,6.38,8.06
    26/11/2018,11:30:51,7.06,7.06,7.62,6.44,8.06
    26/11/2018,11:31:52,N/A,N/A,N/A,N/A,N/A
    26/11/2018,11:32:56,7.25,7.06,7.69,6.38,8.06
    26/11/2018,11:34:00,7.12,7.06,7.62,6.31,8.19
    26/11/2018,11:35:04,7.12,7.06,7.62,6.25,8.12
    26/11/2018,11:36:09,7.19,7.06,7.69,6.31,8.12

It's hard to diagnose these kind of issues, but the mitigation might be:

* Update to the latest OS patches
* Consider alternate 1-wire extensions
* Disable problem sensors
* Replace/Inject approximated values for the N/A readings 



