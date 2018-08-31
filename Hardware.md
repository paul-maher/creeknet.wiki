The Raspberry Pi underpins much of the hardware of the creekNet project. The Pi has in-built support for 1-wire, serial and I2C sensors which makes it the go-to device for this kind of application. For the initial creekNet proof-of-concept we have used a Raspberry Pi zero with a power-over-Ethernet (PoE) connection interfaced to an array of DS18B20 sensors to collect longitudinal temperture data for a creek in a local discovery centre.

As the project is designed to be left outside for long periods of time and subject to harsh salt-water conditions a key driver is to make the system as robust and weatherproof as possible. 

In summary the Creeknet data collector consists of two parts:

### Pi Housing
The larger box, is a water resistant ABS box with locking lid. this houses the raspberry Pi, a PoE extractor, a micro USB network interface and a breakout board. The breakout board initially provides only a connection to the 1-wire interface and 3 LED indicators. It is designed with expansion in mind so there is plenty of room for extending into I2C, serial or other interface. 

To access the expansion board, unplug the 40 Way parallel connector to the Pi. Gently undo the 4 nylon screw and lift the board clear.  To remove the expansion board remove the four retaining metal screw, undo the 1-Wire connector and gently lift the board out. 

### 1-Wire Extender
The second, smaller box basically just provides a parallel connection to all the 1-wire sensors. If further 1-Wire devices are required you can simply daisy chain additional extender boxes up to the limit of the 1-Wire bus. 

Note that the extender box is connected to the Pi Houseing using standard main cable. For clarity the BROWN wire corresponds to the 3.3V power supply and connects to the RED connector on the 1-Wire devices. The BLUE wire corresponds to ground and is connected to the BLACK wire on the 1-Wire devices. The GREEN/YELLOW wire conencts to the remaining connector on the 1-Wire devices, typically this is WHITE

[TODO: This is deprecated - now using 3 way latch housings]
The connector cable is connected to a chocolate-block style connector and protected from mechanical strain with a cable tie. If replacing the cable remember to replace the cable ties as well.

Note the neither box is completely waterproof. To avoid condensation build up both boxes have a small aperture to allow any residual moisture to escape. Hopefully the position will prevent any rain water or insects from getting in.

### Sensors
The temperature sensors are all DS18B20 1-Wire sensors mounted on various length cables, typically 5M, 10M or 15M. Each sensors has two coloured cables ties on the end to aid in identification. This will correspond to values in the JSON configuration file.  These sensors are waterproof but not really designed for salt water so they will occasionally fail. Replacing a sensor should be fairly straight forward requiring a screwdriver and a replacement cable tie. If a glue gun is available then ideally the grommets will be secured with hot glue.

### Power
Power to the unit is supplied via PoE (Power Over Ethernet). Typically this is a 48V source which will allow for a lengthy connection back to the router. the Pi zero and the 1-Wire sensors draw a very low current so there is plenty of spare capacity for expansion. Keep an eye on the current draw though to ensure that the PoE extractor is not overloaded.  The collectors have not been tested during a hot summer so heat management within the Pi housing might also becomes a problem. 

