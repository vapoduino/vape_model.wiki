This page contains the instructions for building the old model I made. Its source code and schematics can be found on [acidg/vapoduino_fatty](https://github.com/acidg/vapoduino_fatty). This page tries to offer all the information needed to complete a build. However, lots of detail are left out, since the fatty only was a prototype and development is stopped. If you think something is missing, just open an issue [here](https://github.com/acidg/vape_model/issues/new).

![Fatty](https://github.com/acidg/vapoduino_fatty/raw/master/images/fatty.jpg)

# Partlist
I built the fatty as a proof-of-concept. Therefore, I mainly used recycled parts from dead electronics devices. That's why it looks rather "hacked together", but on the other side you may be able to rebuild the fatty vaporizer for very cheap.

## Case parts
* Piece of hard wood (oak, beech, ...)
* Acrylic glass (Plexiglass or other) or window glas (more difficult to cut and drill, but more heat resistant)
* Screws and a washer for the glas
* 3mm Plywood for the bottom cover
* 2mm nails for holding the heating wires
* Stainless steel mesh (opening ~200µm, e.g. from a reusable coffee filter)
* Metall or glas pipe for the mouthpiece
* Nichrome wire, the thinner the better. I am using one with a diameter of 0.095mm and 153.8 Ohms per meter.

## Electronic parts
* Arduino  Pro mini 16MHz or equivalent clone. I am running it on 3.3V, because the MAX31865 does not work with 5V.
* PT100 Temperature sensor (like [this one](https://www.ebay.com/itm/290337098394), withstanding 500°C)
* MAX31865: you can buy a breakout-board, or use a self-made PCB from [my eagle files](https://github.com/acidg/vapoduino_fatty) and free chip samples from Maxim ;)
* 3.3V Voltage regulator (e.g. LM1117)
* Logic level mosfet capable of switching min. 10A@3.3V Gate-Source Voltage (e.g. IRL-3803 or IRF3708)
* Several resistors and capacitors (see schematics)
* Tiny LED and resistor for 3.3V
* Nichrome wire (the thinner the better)
* Some kind of power connectors capable of delivering 10A (e.g. 5mm connectors found in laptops)
* One small push button
* Wires of varying thickness and length

## Optional stuff
* Vibration motor and small logic level mosfet for driving
* HC-05 Bluetooth module (or a newer model) for bluetooth capabilites
* 4 pin connector for programming and debugging the arduino in the closed case

# Building the circuit
## Schematics
The complete schematic looks like this:
[![Schematics](https://raw.githubusercontent.com/acidg/vapoduino_fatty/master/images/schematic.svg?sanitize=true)](https://raw.githubusercontent.com/acidg/vapoduino_fatty/master/images/schematic.svg?sanitize=true)
The circuit can be divided in different sections:
[![Schematics Sections](https://raw.githubusercontent.com/acidg/vapoduino_fatty/master/images/schematic_sections.svg?sanitize=true)](https://raw.githubusercontent.com/acidg/vapoduino_fatty/master/images/schematic_sections.svg?sanitize=true)

### ![Voltage Regulation](https://placehold.it/15/fbfa1c/000000?text=asdasdasd) Voltage Regulation
This section converts the input voltage coming from the battery into regulated 3.3V for the Arduino and the MAX31865. The MAX31865 can only be operated with 3.3V! As a regulator, any positive 3.3V regulator capable of delivering 200mA and an input voltage of at least 13V can be used (e.g. the 3.3V version of LM1117).

### ![Heat Control](https://placehold.it/15/ff0000/000000?text=+) Heat Control
This section consists of the heating wire, the logic level mosfet (e.g. IRL-3803 or IRF3708) and two resistors:
R3 with 220 Ohms prevents the Arduino's gate pin D5 from driving to much current into the gate pin. R2 with 10k Ohms pulls the mosfet's gate pin low in case pin D5 of the Arduino is floating.

### ![Voltage Sensing](https://placehold.it/15/5a56ff/123456?text=+) Voltage Sensing
This is simply a voltage divider which converts the batteries maximum voltage into the maximum voltage for the Arduino's ADC. In the case of a LiPo battery with a maximum of 12.6V if fully charged, we want 3.3V for the maximum output of the divider. Therefore, we need 33k Ohms for R5 and 10k Ohms for R6. The output of the divider is connected to A3 of the Arduino.

### ![Push Button](https://placehold.it/15/f29611/00000?text=+) Push Button
This is the button which is used to turn the heat control on. It has a pull down resistor R4 with 10k Ohms and is connected to pin D3 of the Arduino.

### ![LED](https://placehold.it/15/009600/123456?text=+) LED
Simply an LED with appropriate resistor R3 in series. I am using a red led with a 330 Ohms resistor.

### ![MAX31865](https://placehold.it/15/b34996/00000?text=+) MAX31865
The temperature sensing IC which is used to read the temperature values from the PT100. We are using a PT100, since it is smaller and therefore heats up faster. This is useful, since we want to control the temperature of the air flowing through the chamber as precise and quick as possible. The MAX31865 is connected to the hardware SPI of the Arduino. The MAX31965 can only be driven by 3.3V! The PT100 is connected to FORCE- and RTDIN- on the one end, and to FORCE+ and RTDIN+ on the other end.

| Arduino | MAX31865 |
| --- | --- |
| 10        | CS       |
| 11 (MISO) | SDO      |
| 12 (MOSI) | SDI      |
| 13 (SCK)  | SCLK     |

## Connecting the Electronic Components
Since this originally was the first running prototype and I wanted to share a version, which can be easily rebuilt, all electronic parts are inter-connected with wires instead of a single PCB.
You can see a picture of my current electronics bay after a lot of prototyping and several years of usage here:
![Electronics Bay](https://github.com/acidg/vapoduino_fatty/blob/master/images/electronics_bay.jpg?raw=true)

## Optional Components
### Vibration Motor
A vibration motor makes the unit much easier to use, since it can basically be used blind and gives more feedback than just the simple LED.
To integrate it, a small vibration motor, which can be driven by 3.3V is needed. A good source is eBay. Also, to keep the current flow through the pins of the Arduino in its limits, a small logic level n-channel mosfet is needed. Simply connect the gate of the mosfet to pin 9 of the Arduino. The source pin of the mosfet is connected to ground, the drain to the ground of the vibration motor. The other pin of the vibration motor is connected to the 3.3V output of the voltage regulator.

### Bluetooth Module
The [Android app](https://github.com/acidg/vape_app) uses bluetooth for communication with the vaporizer. Therefore a bluetooth module is needed. I am using a HC-05 connected to pin 7 for TX and 8 for RX. Arduino's Software Serial library is used on the corresponding pins in the code.

# Building the case
1. For the body, get your piece of hard wood and cut it to about 80mm x 40mm x 25mm.
![step 1](https://github.com/acidg/vapoduino_fatty/raw/master/images/step_01.png)
2. Drill a hole for the heating chamber with a diameter of about 25mm and a depth of 10mm.
![step 2](https://github.com/acidg/vapoduino_fatty/raw/master/images/step_02.png)
3. Drill another hole concentric to the first one but a little smaller, leaving an edge of about 1mm. This will later connect the heating chamber with the herbs chamber.
![step 3](https://github.com/acidg/vapoduino_fatty/raw/master/images/step_03.png)
4. On the same side, remove wood with a chisel, until you got a bay, which fits all the electronic components. I used a drill beforehand and drilled several holes where the bay should be to get rid of most of the wood and then did the edges with a chisel.
![step 4](https://github.com/acidg/vapoduino_fatty/raw/master/images/step_04.png)
5. Drill a small hole through the center of the two holes for reference.
![step 5](https://github.com/acidg/vapoduino_fatty/raw/master/images/step_05.png)
6. Turn the piece on the other side and drill another hole, also with a diameter of 25mm, using the reference hole from the previous step as a center. Be careful not to drill all the way through, because we will need the remaining edge for holding the mesh later on.
![step 6](https://github.com/acidg/vapoduino_fatty/raw/master/images/step_06.gif)
7. Drill one hole for the mouthpiece with a diameter of about 3mm on the front.
![step 7](https://github.com/acidg/vapoduino_fatty/raw/master/images/step_07.png)
8. Use a bigger drill bit to extend the hole to fit your mouthpiece, but this time do not drill all the way through.
![step 8](https://github.com/acidg/vapoduino_fatty/raw/master/images/step_08.png)
9. Use a 2mm bit for drilling the air holes under the mouthpiece. Drill all the way through the heating chamber until you reach the electronics bay. The holes connecting the heating chamber and the electronics bay will be used to hold the nails for the heating wire.
![step 9](https://github.com/acidg/vapoduino_fatty/raw/master/images/step_09.png)
10. Use a saw and a chisel to cut out a slot for the power plug on the back of the electronics bay.
![step 10](https://github.com/acidg/vapoduino_fatty/raw/master/images/step_10.png)
11. Cut out a 80mm x 40mm piece of plywood as a cover for the bottom. Dry fit the plywood on the bottom and drill 4 holes in the corners through the plywood and into the body to screw it on.
![step 11](https://github.com/acidg/vapoduino_fatty/raw/master/images/step_11.png)
12. Drill a small hole from the top to the electronics bay to fit the LED...
![step 12](https://github.com/acidg/vapoduino_fatty/raw/master/images/step_12.png)
13. ...and one more on the side to fit the pushbutton. Place it wherever you feel it the most comfortable.
![step 13](https://github.com/acidg/vapoduino_fatty/raw/master/images/step_13.png)
14. Cut out a 50mm x 40mm piece of the acrylic glass, dry fit it on the top of the vaporizer and drill a hole for the screw which holds it over the herbs chamber.
![Fitted Mesh](https://github.com/acidg/vapoduino_fatty/raw/master/images/mesh.jpg)
15. Cut two pieces of the mesh. A rectangular one should fit over the hole from the herbs chamber to the mouthpiece and a circular one is put from the top over the heating chamber to keep herbs from falling down. You can see the meshes in the picture of the previous step.

# Winding the Coil for Heating
This is the worst part of building the vaporizer, so take your time and be prepared :smile: 
First, you need to get two times 5 pieces of nichrome wire. Each wire should consume about 500mA at 12.6V (25 Ohms). The wire I am using has 153.8 Ohms per meter, so I aimed for 6.1 cm of wire. Not here, that you will need some extra, since you have to wind them to fit the heating chamber. I used at least 2cm extra on each side. Now use a skewer, skrewdriver or something similar with a diameter of 2-4mm and wind 5 of the wires around, keeping them as tight as possible:
![Winding](https://github.com/acidg/vapoduino_fatty/raw/master/images/winding.jpg)
Now the ends of the coil are connected to the nails by wrapping some thin debugging wire around the ends as seen here:
![Coil](https://github.com/acidg/vapoduino_fatty/raw/master/images/coil.jpg)
Just twist the ends of the debugging wire together:
![Coil Connection](https://github.com/acidg/vapoduino_fatty/raw/master/images/coil_connection.jpg)
