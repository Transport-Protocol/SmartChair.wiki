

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
![Schematic](sensors/assembly/pictures_v2/009_chair.jpg)
![Schematic](sensors/assembly/pictures_v2/010_chair.jpg)
![Schematic](sensors/assembly/pictures_v2/011_chair.jpg)
![Schematic](sensors/assembly/pictures_v2/012_chair.jpg)


















### Untouched chair
![Schematic](sensors/assembly/pictures/01_first_steps_001.jpg)

Preparations to be done before installing the sensors:
 + Remove the black backcover of the back rest. Use the tinsnips to cut the black holding pins.
 + Remove all staples which fix the black back rest fabric. Use the side cutter.
 + Remove all staples which fix the seating fabric. Use the side cutter.

![Schematic](sensors/assembly/pictures/01_first_steps_002.jpg)

![Schematic](sensors/assembly/pictures/01_first_steps_003.JPG)

### Sensor preparations
Here is told how to prepare the different sensors.
#### Pressure
Take 2 different coloured single conductors with the length of 60 cm and cut at total 6 of these pairs.  
Take 2 different coloured single conductors with the length of 80 cm and cut at total 4 of these pairs.

For a better looking conductor pair you could twist them. Therefore you can use a drilling machine.

Now solder the single conductors to the pressure sensor pins. For better understanding, sold the coloured cables to the same pin at every sensor.

#### Gyroscope/Accelerometer



---

## Pressure Sensors
#### Seat
Look at the chair from front.
 1. mark the middle of wodden seat surface
 2. mark two lines rectangular to the line from step 1. First at 12,5 cm from front. Second at 34 cm from front.
 3. mark the spots for the 4 sensors at the lines from step 2. Measurements are shown in picture

![Schematic](sensors/assembly/pictures/02_pressure_001.JPG)

Affix the pressure sensors in the rectangular spots

![Schematic](sensors/assembly/pictures/02_pressure_002.JPG)


#### Back Rest
Look at the chair from front. Remove the back rest from the chair by removing the 2 screws.
 + draw 3 lines between the holes on a level. The line is located in the middle of the holes.
 + draw a line in the middle, rectangular to the 3 lines from step 1.
 + mark the spots for the 6 sensors at the lines from step 2. Measurements are shown in picture X2.

![Schematic](sensors/assembly/pictures/02_pressure_011.JPG)

 + place square cardboard pieces in the middle of the marked spots.
 + mark the correct sensor position on the cardboard pieces.

![Schematic](sensors/assembly/pictures/02_pressure_014.jpg)

 + affix the pressure sensors at the marked spots of the cardboard pieces.

![Schematic](sensors/assembly/pictures/02_pressure_015.jpg)

 + affix the foam material around the sensors. This provides a pressure discharge for the sensors when nobody is using the chair.

![Schematic](sensors/assembly/pictures/02_pressure_016.jpg)

 + now fix the wires with cable ties.

![Schematic](sensors/assembly/pictures/02_pressure_021.jpg)

 + mark the following holes in the back rest foam material.

![Schematic](sensors/assembly/pictures/02_pressure_030.jpg)

 + fill the marked holes with silicone. The filled material has to be higher then the surrounding surface.

![Schematic](sensors/assembly/pictures/02_pressure_031.jpg)

---

## Gyroscopes / Acceleration Sensors Distance

 + drill holes like marked in the pictures.

![Schematic](sensors/assembly/pictures/03_gyro_distance_001.JPG)

 + fix the distance sensor with M4 screws
 + fix the gyroscope with M3 screws. Important! Use plastic shims to avoid short circuits.  

![Schematic](sensors/assembly/pictures/03_gyro_distance_002.jpg)

## Temperature

 + The temperature sensor is attached to the subD connector. Like shown in the subD Schematic:

![Schematic](sensors/pictures/sub-d.png)

 and the analog_measurements schematic:

![Schematic](sensors/pictures/analog_measurements.png)

## Box
 + mark the location for the drilling.

![Schematic](sensors/assembly/pictures/09_box_001.jpg)

 + get a board (in our case wood) an cut it so it fits in the box.

![Schematic](sensors/assembly/pictures/09_box_010.JPG)

 + solder the conductor boards like shown in analog measurements.

![Schematic](sensors/assembly/pictures/09_box_011.JPG)

 + drill holes for the conductor boards and place spacer for the boards. So there is space between the conductor board and the other board.

 + fix the analog measurements board at the spacers.

![Schematic](sensors/assembly/pictures/09_box_012.JPG)

 + fix the gyroscope board at the spacers.
 + the board has a connector which fits at the Pi3B pins.

![Schematic](sensors/assembly/pictures/09_box_013.JPG)

 + fix the Pi at the spacers.
 + plug the arduino into the analog measurements board.
 + plug the mini USB cable to the Pi and the arduino.

![Schematic](sensors/assembly/pictures/09_box_014.jpg)

 + place cable tie pads at the backside of the box.
 + place cable tie pads at the side of the box.

![Schematic](sensors/assembly/pictures/09_box_015.jpg)


 + tie the box with cable ties at the back rest mount.
 + tie the power bank to the side of the box.

![Schematic](sensors/assembly/pictures/09_box_016.jpg)
![Schematic](sensors/assembly/pictures/09_box_017.jpg)
![Schematic](sensors/assembly/pictures/09_box_020.JPG)


## Finished
![Schematic](sensors/assembly/pictures/10_finished_001.jpg)

## Installation and configuration
On the Raspberry Pi runs a raspbian image, which is expanded by following packages
+ python3 - interpreter for python files
+ pyserial - to exchange data between the arduino nano and the raspberry pi
+ pika - to push data into the rabbitMQ
+ I2C - to use the i2c smBus
+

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
