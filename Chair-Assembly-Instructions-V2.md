

# Assembly Instructions

## Planning

#### **Sensor location plan**
![Schematic](sensors/assembly/pictures/00_planning_001.jpg)


## Wiringdiagrams

#### **Analog Measurements**
![Schematic](sensors/pictures/analog_measurements.png)

[Schematic as XML](sensors/schematics/analog_measurements.xml)

[Schematic as PDF](sensors/pdfs/analog_measurements.pdf)

#### **Sub-D Plug**
![Schematic](sensors/pictures/sub-d.png)

[Schematic as XML](sensors/schematics/sub-d.xml)

[Schematic as PDF](sensors/pdfs/sub-d.pdf)

#### **I2C Gyroscope**
For the second I2C address we need to connect the AD0 pin to 3.3V.
The Raspberry Pi board has a pull up resistor to make AD0 default low or high.  

![Schematic](sensors/pictures/circuit_i2c.png)

[Schematic as XML](sensors/schematics/circuit_i2c.xml)

[Schematic as PDF](sensors/pdfs/circuit_i2c.pdf)

---

## First Steps

### Important Notes
+ only use ***massive single conductors***. Massive single conductor are much easier to process.
+ choose specific colours for specific usages. E.g. red for +5V and black for GND.
+ pay attention to a proper ***electrical isolation***. You can use electrical tape and plastic shims to provide these.
+ never fold the ***pressure sensors***. The sensors are not very resistent against bending and folding. Always fix them to a solid and even surface.
+ the ***distance sensor*** needs an even and not glossy surface that it looks on.

### Preparations
Preparations to be done before installing the sensors:
 + Remove the black backcover of the back rest. If it is possible, try to remove the backcover without cutting the holding pins. If that is not possible, use the tinsnips to cut the black holding pins.
 + Remove all staples which fix the black back rest fabric. Use the side cutter.
 + Remove all staples which fix the seating fabric. Use the side cutter.

![Schematic](sensors/assembly/pictures_v2/001_chair.jpg)
![Schematic](sensors/assembly/pictures_v2/002_chair.jpg)

### Sensor Locations
Mark the sensor places on the wooden surface.

![Schematic](sensors/assembly/pictures_v2/003_chair.jpg)
![Schematic](sensors/assembly/pictures_v2/004_chair.jpg)
![Schematic](sensors/assembly/pictures_v2/005_chair.jpg)
![Schematic](sensors/assembly/pictures_v2/006_chair.jpg)
![Schematic](sensors/assembly/pictures_v2/007_chair.jpg)

+ Use the adhesive surface of the sensor to fix the sensor to the wooden surface.
+ Locate the wires as shown in the pictures and solder them to the sensors.

![Schematic](sensors/assembly/pictures_v2/008_chair.jpg)

+ Mount the gyroscope at the chair.
![Schematic](sensors/assembly/pictures_v2/009_chair.jpg)

+ Fabric the blue parts with a 3D printer and install the devices in the printed box.
![Schematic](sensors/assembly/pictures_v2/010_chair.jpg)
![Schematic](sensors/assembly/pictures_v2/011_chair.jpg)

+ Install the distance sensor like shown in the picture.
+ Fix the box and the power bank slot to the chair.
![Schematic](sensors/assembly/pictures_v2/012_chair.jpg)

+ Fill the holes in the backrest that are above the sensors with silicone. (The locations are depending on the sensor location!)
![Schematic](sensors/assembly/pictures/02_pressure_031.jpg)

+ The finished product! The backrest was
![Schematic](sensors/assembly/pictures_v2/013_chair.jpg)

---
+ I2C is not turned on by default. We can use raspi-config to enable it.

## Tools
Short list of used tools
+ side cutter big / small
+ soldering bolt
+ tinsnips - for the backcover
+ flatbladed screwdriver small
+ Philips-tip screwdriver small and big
+ cordless drill and drills in different sizes
+ cable stripper
+ flat pliers

## Components
List of used components
Conrad:
+ Raspberry PI 3
+ MicroSD
+ Micro USB
+ Mini USB
+ Box
+ Digital Temperature-Sensor TSIC306
+ Distanzsensor GP2Y0A21YK0F
+ Pressure-Sensor Interlink FSR406
+ PowerBank

Reichelt:
+ Arduino Nano
+ Analog multiplexer
+ Single conductor 4 different colours 0,75mm²

Amazon:
+ Neuftech GY-521 MPU-6050 Module 3 axis Accelerometer Gyroscope for Arduino Raspberry Pi

Small parts:
+ Cable ties
+ Electrical tape
+ Resistor 1K und 10K
+ Screws, Spacer, nut, shim, etc.
+ Perfboard
+ SubD connector
+ Single conductor 4 different colours

For fotos and demo look at [Facebook](https://www.facebook.com/CADS.HAW.HAMBURG/) or at our homepage [CaDS Group at HAW HAmburg](http://www.scimbe.de)
