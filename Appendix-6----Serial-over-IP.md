## Serial communications over TCP/IP

If you want to use the Serial over TCP/IP feature you must have a device that is connected to the serial port that will transfer TCP/IP socket data to and from the serial port. Many companies make these devices. The deice use in testing is the [USR-W610](https://www.usriot.com/products/serial-to-wifi-converter.html). This device is inexpensive and does work however the documentation and web based setup is a bit lacking due to the language translation to English from Chinese. These models have been tested and also work : USR-TCP232-410S and a USR-TCP232-306 

The entries required for enabling serial over IP are in the [/etc/genmon.conf](https://github.com/jgyates/genmon/wiki/1----Software-Overview#configuring-genmonpy) file. These entries can be updated in the file or via the web interface.
 
The following are the requirements for a Serial to IP device needed to be used by the software.

* The device must support TCP sockets (most support both TCP and UDP)
* The device must support transparent communications (i.e. just pass the data along, do not do any protocol processing, most do)

In addition, you should consider the following when thinking about using serial over TCP:

* You should consider how the device is powered. Ideally you would power the device from the 5V supply in the generator controller connector or from the battery. If you use another power source you will need to make sure there is a common ground between the serial IP device and the controller.
* You should consider networking factors like signal strength and signal quality of WiFi as they will effect the responsiveness of the software.
* The packet through put is slower. My testing shows 64 packets per second for direct serial vs around 20 packets per second for TCP/IP. This will vary depending on network conditions and quality of the serial IP server device you use (I used and inexpensive one).
* The serial to IP devices typically offer may configurations options for networking. Please be sure you have the networking knowledge to setup the device before using.
* The project software does not setup the serial IP device. The data rate, IP address, port number, network bridging options must be setup before using the device with the project software.

The program [sockettest.py](https://github.com/jgyates/genmon/wiki/1----Software-Overview#otherappssockettestpy-optional) will perform a simple loopback test over TCP sockets. You can use this test to validate your settings before you use the device with the software.

You will need to configure the software from the web interface or by editing the /etc/genmon.conf file to enable the serial over IP functionality and tell the software the IP address and port number used.
