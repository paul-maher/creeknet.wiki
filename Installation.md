### Install 1-Wire

1. Install and update Raspberry Pi on SD card.
If you are unsure how to do this there are many excellent resources on the internet to guide you through. 

1. Connect up a keyboard and monitor (and mouse if your build automatically takes you into the graphical interface) then use the Pi configuration tool to set the Pi to boot onto the command line (CLI) and expand the filesystem to use the whole of the SD card.

1. Make sure the timezone is set up to suit your requirements. If you set it to use the local time than the times in the log files will automatically follow DST settings. Otherwise leave it at default to use GMT/UTC. The local timezone setting is configured by using the commmand:

        sudo raspi-config
    
1. Enable 1-Wire. You need to edit /boot/config.txt You can edit that file with nano by running sudo nano /boot/config.txt and then scrolling to the bottom and add

        dtoverlay=w1-gpio

    Then reboot the Pi

1. We will be using the most excellent 1-Wire libraries from Adafruit: [Adafruit Python Libraries](W1ThermSensor). Follow those instructions to install the libraries, i.e:

        sudo apt-get install python3-w1thermsensor

1. Shutdown the Pi, not strictly necessary but reduces risk.

1. Now attach your 1-Wire 18B20 sensors to the screw terminals in the connector box. If necessary drill any extra holes required.

1. Restart the Pi.

1. Use the w1thermsensor command to list out the hardware ID's, i.e:

        w1thermsensor ls

    Make a note of the hardware id's as you will need these for a later step

### Install MAZI Back end components

TODO

### Install and configure Creeknet

1. Create the directories 
    /home/pi/creeknet
    /home/pi/creeknet/utils
    /home/pi/creeknet/logs
    /home/pi/creeknet/trace

1. Copy creeknet Python files, 

1. Edit creeknetcfg.json and paste in the hardware IDs you got from the w1thermsensor command. Change the name prefix and descriptions to reflect your environment.

1. Set the creeknet software to run automatcially on reboot. Edit the crontab file using the command 

        sudo crontab -e

    And add these lines to the bottom of the file:

        # Start Creeknet Data Collector
        @reboot sudo python3 /home/pi/development/1wtemp/creeknet.py

1. Connect the collector unit to the PoE source and reboot. Within a few seconds the green LED should start to flash at 1Hz. If the other LEDS comes on check the troubleshooting page for hints;



