
# Overview

The general design of genmon.py is fairly simple. The application has a main python class named GeneratorDevice and two sub classes for serial communications, and email functionality. The following is a list of the classes and modules, their functions and threads:

* GeneratorDevice class - Main Application
   * ProcessThread - Uses for polling the generator controller registers using Modbus over serial communications. A cached set of registers is maintained. The cached registers are checked for generator events and used to to display information via commands and the web interface.
   * MonitorThread - Used to display information to the console if enabled in genmon.conf. Reads from the cached copy of registers.
   * InterfaceServerThread - Supports a TCP socket server interface that allows external applications (ClientInterface.py, web interface, Nagios) to retrieve information and send commands to the generator
   * ComWatchDog - A thread that monitors communication with the controller and sends a notice if no data has been received for more than a minute. How often it checks comes from the controller's protocol (see [Controllers and Protocols](#controllers-and-protocols) below).
   * DebugThread - Not active by default unless enabled in genmon.conf. This thread is used for monitoring unknown registers in the Controller for changes.
   * SerialDevice class - Handles serial communications. Uses external python module pyserial for low level serial communications.
      - Receive Thread - Used for polling serial port and storing received data in a buffer.
   * MyMail class - Handles transmitting and receiving mail (contained in the file mymail.py)
      - Email Command Thread - Used for polling the specified IMAP mail box folder for incoming main with commands in the subject field.
   * MyLog python module - Sets up logging for all other classes (contained in the file mylog.py)
   * MyThread python module - Helper functions for thread handling (contained in mythread.py)
   * crcmod - external python module for calculating the Modbus CRC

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
