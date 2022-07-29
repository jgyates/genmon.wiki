## Serial communications over TCP/IP

The software communicates with the generator using the Modbus protocol. There are two protocol variants of Modbus: Modbus RTU and Modbus TCP. Modbus RTU is typically used over a serial link and Modbus TCP is over a TCP/IP network. It is possible to transport Modbus RTU over TCP/IP. So this results in three options.

1) Modbus RTU over serial
2) Modbus RTU over TCP/IP (serial over TCP/IP. This includes the CRC found in Modbus RTU)
3) Modbus TCP (additional header is added to Modbus RTU and no Modbus CRC is used since TCP/IP has error checking)

### Serial Over TCP/IP
If you want to use the Serial over TCP/IP feature you must have a device that is connected to the serial port that will transfer TCP/IP socket data to and from the serial port. Many companies make these devices. The device use in testing is the [USR-W610](https://www.pusr.com/products/1-ports-wifi-to-serial-converters-usr-w630.html). This device is inexpensive and does work however the documentation and web based setup is a bit lacking due to the language translation to English from Chinese. These models have been tested and also work : USR-TCP232-410S and a USR-TCP232-306

The entries required for enabling serial over IP are in the [/etc/genmon/genmon.conf](https://github.com/jgyates/genmon/wiki/1----Software-Overview#configuring-genmonpy) file or in the web interface.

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

### Modbus TCP
The Genmon software also supports Modbus TCP (starting with V1.16.00). This has only been tested with PowerZone controllers. This can be enabled on the settings page in the web interface.

### DIY Serial over IP Using and ESP32

User @gregmac used a unique approach to serial over IP with genmon. He used an ESP32 as the serial to IP server over WiFi. His approach is described [here](https://gist.github.com/gregmac/d56281e91b91972e3eab288c4336c9de).
