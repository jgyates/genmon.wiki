
## Creating a Cable
To make a cable to connect your raspberry pi to your generator controller you will need a raspberry pi, a TTL to RS-232 level converter to change the serial port signals from the Pi from 3.3V to RS-232 voltage levels, wire, a molex connector, at least 2 molex pins and a crimping tool. The [Hardware Wiki Page](https://github.com/jgyates/genmon/wiki/Hardware) includes part numbers all of these items. If you are new to using crimp tools to create cable connectors, I would suggest [YouTube](YouTube.com) as a resource. There are many "How To" videos that should help with any learning curve. I searched on "Molex Crimping Tool" and found a few.

This is a video on how to [Crimp Molex Connectors](https://www.youtube.com/watch?v=ofh998RCBY0&t=150s)

All diagrams shown are available in the [Diagrams](https://github.com/jgyates/genmon/tree/master/Diagrams) folder in the project repository.

Wiring Diagram:
![Wiring Diagram](https://raw.githubusercontent.com/jgyates/genmon/master/Diagrams/Cable_Connections.jpg)

Molex Pinout (Digikey P/N WM3703-DN):
![Molex Pinout](https://raw.githubusercontent.com/jgyates/genmon/master/Diagrams/Molex_Pinout.png)

Schematic:
![Wiring Schematic](https://raw.githubusercontent.com/jgyates/genmon/master/Diagrams/wiring_schematic.png)

Evolution and Nexus Aux Port Pinout:

    Pin 7  - Received to the Controller, connect to Transmit on the Pi
    Pin 8  - Transmit from Controller, connect to Receive on the Pi
    Pin 1  - 5V. This is an optional method for powering your Pi
    Pin 2  - Ground. 

Unless you Pi power supply ground is common to the generator battery ground you will need to connect ground to your serial ground on your Pi.


Note that depending on your generator model and your controller type, the position of the molex connector on the back of your generator will vary. The following is a picture of the connector. It will be an eight pin connector and it may have a sticker over it. There are a separate models of the Nexus and Evolution Controllers for liquid cooled and air cooled generators and the placement of the connector is different for each model. The connector should be the only eight pin connector on the back of your generator controller.

The length of your cable is also specific to your generator model and type.

Controller Connection:
![Controller Connection](https://raw.githubusercontent.com/jgyates/genmon/master/Diagrams/Controller_connection(Nexus).jpg)

