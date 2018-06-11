
## Generac H-100 Controller Support

The default configuration of the software supports the Evolution and Nexus controllers. To enable support for the H-100 Controller modify your /etc/genmon.conf file in this way:

***Change the Modbus address used*** - The modbus address used by the software can be changed in the /etc/genmon.conf file. The default value is the address used by the Evolution and Nexus controllers so this parameter will need to be changed. The H-100 has a configurable modbus slave address, the default is 100 decimal ( 64 hex). Change the following entry in the configuration file:

    address = 64

***Enable the H-100 support*** - To enable the support for the H-100 controller, modify the following entry to your /etc/genmon.conf file:

    controllertype = h_100


***Serial configuration*** - The software expects to communicate with the controller as the Modbus master, the controller is the slave. The software communicates at 9600 baud, no parity, 8 data bits and 1 stop bis. Typical use would utilize the RS-232 connection on the front of the controller.

 ***Other Parameters*** - All other H-100 specific parameters are set from the web interface Settings page.
   