
## Creating a Cable
To make a cable to connect your raspberry pi to your generator controller you will need a raspberry pi, a TTL to RS-232 level converter to change the serial port signals from the Pi from 3.3V to RS-232 voltage levels, wire, a molex connector, at least 2 molex pins and a crimping tool. The [Hardware Wiki Page](https://github.com/jgyates/genmon/wiki/Hardware) includes part numbers all of these items. If you are new to using crimp tools to create cable connectors, I would suggest [YouTube](YouTube.com) as a resource. There are many "How To" videos that should help with any learning curve. I searched on "Molex Crimping Tool" and found a few.

This is a video on how to [Crimp Molex Connectors](https://www.youtube.com/watch?v=ofh998RCBY0&t=150s)

An alternative, and possibly easier method for creating a cable is to purchase the following two items and splice them together:

* Cable Connector for interfacing to generator. Available at [amazon](https://www.amazon.com/gp/product/B000M802RG) or [ebay.com](https://www.ebay.com/itm/8-8-pin-12V-Power-Extension-Cable-Male-to-Female-EPS-P4-ATX-Motherboard-CPU/282799189968?hash=item41d8252fd0:g:ftEAAOSw9NBaUHOz)
* [Interface for DB-9 serial](https://www.amazon.com/gp/product/B01C2V2E8U)

Depending on the length of cable you need you may need to buy multiple cable connector and connect them together.

Another thing to consider when making a cable: Make sure your connections to the molex are secure. Depending on your generator and the mounting of your equipment, vibrations could cause loose molex pins to introduce serial data errors that are only appear when the generator is running.

### RS-232 Pinout

Depending on the type of TTL to RS-232 converter you use, your converter may have a male or female DB-9 connector. If you use a male connector this is typically a DTE interface and pin 2 is receive (input) and pin 3 is transmit (output). A female interface is typically a DCE interface and pin 3 is receive (input) and pin 2 is transmit (output). In most wiring diagrams the DTE list the actual name of the signal (e.g. Tx or Rx) and on DCE interfaces list what you should connect the far end to. This allows DTE and DCE connections to be directly connected via a straight cable. Since we are connecting to a molex connector with a custom cable you must be aware of the type of connector you use. The following links describe the differences between DTE and DCE connectors:

[Differences between DTE and DCE](http://ltxfaq.custhelp.com/app/answers/detail/a_id/1216/~/rs232---dte-and-dce-connectors)

[RS-232 Pinout](http://www.bb-elec.com/Learning-Center/All-White-Papers/Serial/FAQ-RS-232-Connections-That-Work.aspx)

 
All diagrams shown are available in the [Diagrams](https://github.com/jgyates/genmon/tree/master/Diagrams) folder in the project repository.

Wiring Diagram with Female (DCE) or Male (DTE) connector:

![Wiring Diagram](https://raw.githubusercontent.com/jgyates/genmon/master/Diagrams/Cable_Connections.jpg)

Molex Pinout (Digikey P/N WM3703-ND):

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

