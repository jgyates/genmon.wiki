## Serial Troubleshooting

If you have followed the directions on (this)[https://github.com/jgyates/genmon/wiki/3.2--Setup-Your-Pi-and-Serial-Port] page and are experiencing problems, this document is a guide for troubleshooting serial issues.

### Make Sure You Have the Correct Hardware
The RS-232 converter board needs to support 3.3Vs and the board should be powered from the 3.3V (pin 1 on the Pi connector) supply on the Raspberry Pi. 
### Make Sure You Have the Pi Properly Grounded 
The controller and the pi need to have a common ground. You can achieve this by getting power and ground the pi to the battery via a 12V to USB converter or you can power from another source (Controller Molex connector, Power over Ethernet, etc.). If you power from a source other than the battery you will need to connect a ground wire from the molex connector on the controller to the RS-232 9-pin connector. 
## Verify Your Pi Serial Sort is Setup Correctly 
The setup guide details the steps needed to setup your pi. To validate this setup you can use the program (serialconfig.py)[https://github.com/jgyates/genmon/wiki/1----Software-Overview#serialconfigpy-optional]. This program is located in the /OtherApps directory in the project repository and it will validate your settings are correct.
## Run a Loopback Test 
There are three types of loopback tests you can run. Each of the tests use the program (serialtest.py)[https://github.com/jgyates/genmon/wiki/1----Software-Overview#otherappsserialtestpy-optional] provided in the project repository. ***When running serialtest.py you must make sure that gennmon.py is not running.*** To stop genmon.py you you can type: bash 
./startgenmon.sh stop

The three tests are:
  a) Loopback pin 8 (transmit) and pin 10 (receive) at the pi expansion connector. This test requires no cables and will validate that your serial port is setup for use by the program. 

make sure genmon is not running.



Verify your serial port is working
  serialconfig.py
  loopback at GPIO header
  loopback at RS-232 DB-9 connector
  loopback through cable

Verify your cable is working
Crossed Tx and Rx?
Ground serial and pi ground

vcgencmd get_throttled
