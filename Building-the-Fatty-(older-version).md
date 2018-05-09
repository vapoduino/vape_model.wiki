# Partlist
When prototyping I usually am using recycled parts from dead electronics devices. That's why you may be able to rebuild the fatty vaporizer for very cheap.

## Case parts
* Piece of hard wood (oak, beech, ...)
* Acrylic glass (Plexiglass or other) or window glas (more difficult to cut and drill, but more heat resistant)
* Screws and a washer for the glas
* Plywood for the bottom
* Thin nails for holding the heating wires
* Stainless steel mesh (opening ~200µm, e.g. from a reusable coffee filter)
* Metall or glas pipe for the mouthpiece
* Nichrome wire (the thinner the better)

## Electronic parts
* Arduino  Pro mini or equivalent clone
* PT100 Temperature sensor (like [this one](https://www.ebay.com/itm/290337098394), withstanding 500°C)
* MAX31865 (breakout-board, or make a PCB and order free samples from Maxim)
* 3.3V Voltage regulator (e.g. LM1117)
* Logic level mosfet capable of switching min. 10A@3.3V Gate-Source Voltage (e.g. IRL-3803 or IRF3708)
* Several resistors and capacitors (see schematics)
* Tiny LED and resistor for 3.3V
* Nichrome wire (the thinner the better)
* Some kind of power connectors capable of delivering 10A (e.g. 5mm connectors found in laptops)
* Wires of varying thickness and length

## Optional stuff
* Vibration motor and small logic level mosfet for driving
* HC-05 Bluetooth module (or a newer model) for bluetooth capabilites
* 4 pin connector for programming and debugging the arduino in the closed case

# Building the case
Get your piece of hard wood and cut it to about 8cm x 4cm x 2,5cm