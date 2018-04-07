The Raspberry Pi underpins much of the hardware of the creekNet project. The Pi has in-built support for 1-wire, serial and I2C sensors which makes it the go-to device for this kind of application. For the initial creekNet proof-of-concept we have used a Raspberry Pi zero with a power-over-Ethernet (PoE) connection interfaced to an array of DS18B20 sensors to collect longitudinal temperture data for a creek in a local discovery centre.

As the project is designed to be left outside for long periods of time and subject to harsh salt-water conditions a key driver is to make the system as robust and weatherproof as possible. 

In summary the Creeknet data collector consists of two parts:

### Pi Housing
The larger box, is a water resistant ABS box with locking lid. this houses the raspberry Pi, a PoE extractor, a micro USB network interface and a breakout board. The breakout board initially provides only a connection to the 1-wire interface and 3 LED indicators. It is designed with expansion in mind so there is plenty of room for expansion into I2C, serial or other interface. 

### 1-Wire Extender
The second, smaller box basically just provides a parallel connection to all the 1-wire sensors. If further 1-Wire devices are required you can simply daisy chain additional extender boxes up to the limit of the 1-Wire bus. 

Note that the extender box is connected to the Pi Houseing using standard main cable. For clarity the BROWN wire corresponds to the 3.3V power supply and connects to the RED connector on the 1-Wire devices. The BLUE wire corresponds to ground and is connected to the BLACK wire on the 1-Wire devices. The GREEN/YELLOW wire conencts to the remaining connector on the 1-Wire devices, typically this is WHITE


TODO
