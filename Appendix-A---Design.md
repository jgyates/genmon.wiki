# Overview

Genmon is a set of python programs that work together. genloader.py checks that the python modules each program needs are installed, then starts the programs enabled in genloader.conf:

* genmon.py - The core program. It talks to the generator controller, keeps the logs, sends notices and answers commands from the other programs over a TCP socket.
* genserv.py - The web interface (Flask, served by cheroot, port 8000 by default). It gets everything it shows from genmon.py over the socket.
* Add ons (addon/*.py) - Optional programs, enabled on the Add Ons page: MQTT, Home Assistant, notifications (Pushover, Slack, SMS, ...), GPIO, external tank and sensor data, and others. They also talk to genmon.py over the socket.

The programs run as separate processes, so an add on that stops does not stop genmon.py. genloader.py starts, stops (-x) and restarts (-r) all of them; startgenmon.sh and the restart and update buttons of the web interface use it.

## The socket interface

genmon.py listens on TCP port 9082 (server_port in genmon.conf). A client connects, receives a one line status, then sends commands such as "generator: status_json" and gets the answer. genmonlib/myclient.py (ClientInterface) is the client the other programs use, and genmonlib/mynotify.py (GenNotify) builds on it for add ons that want a call back when the generator state changes (running, exercising, alarm, utility power lost or restored, ...). See [Appendix C](https://github.com/jgyates/genmon/wiki/Appendix-C--Interfacing-Generator-Monitor-to-External-Applications) for the commands.

# genmon.py

genmon.py is the Monitor class. At startup it reads genmon.conf, sets up email (MyMail) and two internal message pipes, then creates the controller object for the controller type set in genmon.conf (see [Controllers and Protocols](#controllers-and-protocols) below). Everything specific to a generator controller is in the controller object; the Monitor class handles what is the same for all of them.

Threads of the Monitor class:

* InterfaceServerThread - Accepts connections on the socket interface. Each connection is handled by its own SocketWorkThread, which passes the commands to ProcessCommand.
* ComWatchDog - Monitors communication with the controller and sends a notice if no data has been received for more than a minute. How often it checks comes from the controller's protocol (see [Controllers and Protocols](#controllers-and-protocols) below). It also checks for software updates and keeps the console logs small.
* TimeSyncThread - Sets the generator controller's time from the system time, once at startup or on a schedule, and when daylight saving time changes (if enabled).
* WeatherThread - Reads the weather for the Dashboard (MyWeather, if enabled).
* Mail threads (MyMail, genmonlib/mymail.py) - SendMailThread sends email from a queue; EmailCommandThread reads commands from an IMAP folder (if enabled).
* Pipe threads (MyPipe, genmonlib/mypipe.py) - Notices (alarms, outages, communication lost, ...) go through the Message pipe and problem reports through the Feedback pipe; the Monitor class sends them by email.

Threads of the controller (GeneratorController, genmonlib/controller.py):

* ProcessThread - Polls the generator controller: InitDevice() reads what is needed at startup, then MasterEmulation() reads the registers over and over. The values are kept in the controller (the register cache); the status, logs and web pages are made from it, so commands do not wait for the generator controller.
* CheckAlarmThread - Checks for alarms and unknown events when the ProcessThread asks it to (e.g. after reading the registers at startup or when an alarm register changes).
* PowerMeter - Records the power output in the power log (kwlog.txt), used for the power chart and the fuel estimates, and checks the fuel level. Only if the controller reports power.
* FuelLogger - Records the fuel level in the fuel log (fuellog.txt), if a fuel level is available and the fuel log is enabled.
* SensorCollectionThread - Records the sensor values for the charts (the sensordata folder in the config folder), if enabled.
* MaintenanceHouseKeepingThread - Every 10 minutes updates the monthly power, fuel and run hour totals, the estimated fuel in the tank and the hours of fuel remaining.
* DebugThread - Off unless enabled in genmon.conf. Reads unknown registers and reports the ones that change, to help find what they hold.

The protocol object of the controller has its own threads (e.g. SerialReadThread in genmonlib/myserial.py, which reads the serial port into a buffer).

The threads are MyThread objects (genmonlib/mythread.py) kept in a Threads dictionary in each class. A class merges the threads of the objects it owns into its own (MergeDicts), so genmon.py can stop all of them when it closes. If a thread has stopped, System Health on the Monitor page shows "Threads are dead".

# Controllers and Protocols

genmon.py runs one controller object, chosen by the controller type (controllertype in genmon.conf). Each controller type is a class derived from GeneratorController (genmonlib/controller.py), which holds the code all controllers share: logs, outage and power tracking, buttons, the web interface data, and so on.

Each controller keeps the object it uses to talk to the generator controller in self.Protocol. The protocol is chosen by the controller type: a controller that speaks Modbus always uses a Modbus protocol class.

| Controller type (controllertype) | Class | File | Protocol class |
|---|---|---|---|
| generac_evo_nexus | Evolution | generac_evolution.py | ModbusEvo2 |
| h_100 | HPanel | generac_HPanel.py | ModbusProtocol |
| powerzone_pro | PowerZonePro | generac_powerzone_pro.py | ModbusProtocol |
| custom | CustomController | custom_controller.py | ModbusProtocol |

In simulation mode every controller uses ModbusFile, which reads the register data from a file instead of a serial port.

The protocol classes:

* ProtocolBase (genmonlib/protocolbase.py) - The base class of every protocol. It holds what the shared code (controller.py and genmon.py) uses from self.Protocol:
   - RxPacketCount, TxPacketCount - packets received and sent. Communication is seen as active while RxPacketCount changes.
   - BetweenFrameDelay - delay in seconds between requests (0 for none)
   - CommAccessLock - a lock that keeps a sequence of requests together (e.g. a remote command)
   - Threads - the protocol's threads, added to the controller's threads
   - GetCommStats(), ResetCommStats() - the Communication Stats on the Monitor page. Keep the "Packet Count" entry: the Home Assistant add on reads it.
   - GetWatchdogPollTime() - seconds between the ComWatchDog checks. It must be longer than the slowest request, or a slow but working link looks like no communication between two checks.
   - Flush(), Close()
* ModbusBase (genmonlib/modbusbase.py) - Derived from ProtocolBase. Modbus settings, error counters and stats.
   - ModbusProtocol (genmonlib/mymodbus.py) - Modbus RTU over a serial port or serial over TCP, and Modbus TCP
      - ModbusEvo2 (genmonlib/modbus_evo2.py) - ModbusProtocol with the additions for the Evolution 2.0 controller
   - ModbusFile (genmonlib/modbus_file.py) - register data from a file, for simulation

A controller creates its protocol object with GeneratorController.CreateProtocol(protocol_class, **kwargs). In simulation mode this makes a ModbusFile; otherwise it calls protocol_class(self.UpdateRegisterList, config=self.config, **kwargs). Either way it adds the protocol's threads to the controller's. The default class is ModbusProtocol, e.g.

    self.CreateProtocol()                   # H-100, Power Zone
    self.CreateProtocol(ModbusEvo2)         # Evolution / Nexus
    self.CreateProtocol(rate=self.SerialBaudRate, Parity=self.SerialParity, OnePointFiveStopBits=self.SerialOnePointFiveStopBits)   # custom

## Adding a controller that does not use Modbus

A controller that speaks Modbus can use the Modbus classes directly, including their Modbus specific members (error counters, packet timeout). A controller that uses another protocol:

* Derives its protocol class from ProtocolBase and keeps RxPacketCount up to date, so the ComWatchDog and the Monitor page work. It overrides GetWatchdogPollTime(), GetCommStats(), Flush() and Close() as needed.
* Creates it with CreateProtocol(its protocol class, ...), or overrides CreateProtocol() if the class takes other arguments or the controller needs something else in simulation mode.

Some of the shared code in GeneratorController still assumes Modbus registers: the cached register lists (Holding, Inputs, Coils, FileData), the register commands (registers, getregvalue, readregvalue, writeregvalue), button command sequences that write registers ("reg"), and the DebugThread. A controller that does not use Modbus overrides these or does not use them. These will be made general when support for the first such controller is added.

# genmonlib

The modules shared by the programs (in the genmonlib folder below genmon.py):

* Base classes: mycommon.py (MyCommon: common helpers and the Threads dictionary), mysupport.py (MySupport: config, file and thread helpers used by most classes), mythread.py (MyThread), mylog.py (log files), myconfig.py (MyConfig: reads and writes the .conf files), myfileutil.py (crash-safe file writes and file locks), program_defaults.py (default paths and ports)
* Controllers: controller.py (GeneratorController), generac_evolution.py, generac_HPanel.py, generac_powerzone_pro.py, custom_controller.py (controllers defined by a JSON file in data/controller, see [Appendix N](https://github.com/jgyates/genmon/wiki/Appendix-N-Genmon-Supporting-Other-Controller-Types)), mytile.py (the gauges and graphs on the Dashboard)
* Protocols and communication: protocolbase.py, modbusbase.py, mymodbus.py, modbus_evo2.py, modbus_file.py, myserial.py (serial port, pyserial), myserialtcp.py (serial over TCP)
* Interprocess: myclient.py (ClientInterface), mynotify.py (GenNotify), mypipe.py (MyPipe), mymsgqueue.py (message queue with retry)
* Notices: mymail.py (email), mymodem.py (SMS by cellular modem), myvoipms.py (SMS by voip.ms)
* System: myplatform.py (Raspberry Pi and Linux information: CPU temperature, throttling, WiFi, ...)
* Web interface: genservsettings.py (the settings on the Settings, Advanced and Add Ons pages), mywebserver.py (the cheroot web server), mytls.py (TLS settings for add ons that connect to a server), mycrypto.py (AES encryption)
* Fuel and weather data: myweather.py, mytankutility.py, mycentriconnect.py, mymopeka.py, gaugediy.py

The external python modules genmon uses are listed in requirements.txt (e.g. pyserial for the serial port, crcmod for the Modbus CRC, Flask and cheroot for the web interface).
