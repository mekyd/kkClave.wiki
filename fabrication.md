# Fabrication Notes
1. [Build](#build)
   1. [Fridge Selection](#selecting-a-frankenfridge)
   2. [Fridge Preparation](#preparing-the-frankenfridge)
   3. [Clave Assembly](#creating-the-clave)
2. [Wiring](#wiring)
   1. [Diagram](#diagram)
   2. [Wire Gauges](#wire-gauges)

## Build
### Selecting a Frankenfridge:
* Single swing door fridge or smaller, a 600 w heater will have trouble with much more than that
* Lightbox needs to be serviceable or removable, its best to replace this with a sheet of plastic or MDF
* Its easiest for wiring sake to get a fridge whose lightbox overlaps the internal vessel to simplify wiring access
### Preparing the Frankenfridge:
* Make sure the fridge is unplugged and disconnected from power supply, if you have no plans to integrate a cooling cycle its best to cut the power cord all together to avoid mistakes
* Remove the lightbox front panel and bulb
* Disassemble the light ballast and safely cap and terminate any wire ends
* Drill a whole in the bottom of the back of the light box to create a conduit between the lightbox and the main vessel of the fridge
* cut holes in the side or top of the lightbox for power supply, ethernet, sd, and usb connectors, mount the connectors
* Cut holes for power panel and io panel into the new light lightbox front panel
![Prepped](https://github.com/cdyn/kkClave/blob/master/images/kkClave_fridgeTeardown.jpg)
### Creating the Clave:
* pull sensor and load wires from the control box trough the conduit whole
* place the heater in the bottom of the vessel
* tuck the led strip, vertically facing rearwards into the shelf rack 
place one sensor 3/4 and the other 1/4 of the way down the vessel
* mount the power and io panels
* tuck the control box into the lightbox and connect all loads, relays, and external connectors
## Wiring
### Diagram:
![Circuit Diagram](https://github.com/cdyn/kkClave/blob/master/images/kkClave_circuit.png)
### Wire Gauges:
* Make sure to use 14 awg wire from the supply socket to the main power breakout
* Use 18 awg for all individual 120V loads and relay connections not really meant for loads greater than 800W
* Use 18 awg and barrel jacks for all 12V supply and loads
* 20+ awg should be used for all sensor cabling runs (5v)