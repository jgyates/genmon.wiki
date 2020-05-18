GenMon supports multiple ways to export information to external applications. Applications can interface via TCP/IP. The ClientInterface.py python module is a wrapper for TCP/IP communications to GenMon. In addition the web server application [genserv.py](https://github.com/jgyates/genmon/wiki/1----Software-Overview#genservpy-web-applicationoptional) is an additional layer that uses [ClientInterface](https://github.com/jgyates/genmon/wiki/1----Software-Overview#clientinterfacepy) module internally to expose a web based interface. Both the ClientInterface and the web interface support exporting data in ASCII and [JSON](https://en.wikipedia.org/wiki/JSON) format. The ClientInterface supports many [commands](https://github.com/jgyates/genmon/wiki/1----Software-Overview#genmonpy-required) to export data which are documented in the Genmon documentation. In addition JSON specific commands have been added. These JSON commands mimic existing GenMon commands in the type of data that is exported, however the format of the data is JSON instead of ASCII. The JSON commands are:


* status_json - export generator status
* outage_json - export outage information
* maint_json - export maintenance information
* monitor_json - export information about genmon
* logs_json - export generator logs
* registers_json - export primary registers of the generator controller
* allregs_json - export primary registers and raw log registers


The following repository items are examples of how to interface to Genmon:

* Web UI - [genserv.py](https://github.com/jgyates/genmon/blob/master/genserv.py), [/static/genmon.js](https://github.com/jgyates/genmon/blob/master/static/genmon.js). These modules show how to interface to genmon via the web interface.
* Web UI = [/static/internal.js](https://github.com/jgyates/genmon/blob/master/static/internal.js). This modules uses JSON formatted data to display registers.
* [ClientInterface.py](https://github.com/jgyates/genmon/blob/master/ClientInterface.py) - This command line application uses the myclient.py python module to make socket calls. See the genmon documentation for use.
* [ClientInterface.java](https://github.com/jgyates/genmon/blob/master/OtherApps/ClientInterface.java) - This java module is the java equivalent of myclient.py. It has had minimal testing but is provided as an example of interfacing to genmon via java
If there are any questions regarding how to interface to genmon, feel free to open a thread in the issues section of this project.

## Displaying External Information in the Web UI
The Generator Monitor can display end user data on the Monitor page in the Web Interface. Data is imported into the Generator Monitor by storing JSON formatted data in a file named "userdefined.json" in the genmon directory. The directory can be changed via the advanced settings (double click the gear icon in the upper right).

## Home Automation
There are a few folks who have integrated Genmon with some home automation software like NodeLink and Home Assistant. For more info search the issues in this project for the "automation" label. To better integrate with home automation software, the program [genmqtt.py](https://github.com/jgyates/genmon/wiki/1----Software-Overview#genmqttpy-optional) was created to import genmon data into a MQTT broker. MQTT is a transport protocol that is used in "Internet of Things" (IoT) and Home Automation applications.
