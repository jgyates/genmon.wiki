
# General Information
Some of the information displayed by genmon.py and genserv.py can be read from the Generac Generator Evolution or Nexus Control Panel. Additional information can be obtained from the Dealer Menu. WARNING: Changing settings without knowing the effect on your generator can be dangerous to the health of your equipment, proceed with caution.

To access Dealer Menu on the controller, from the top menu selection (SYSTEM, DATE/TIME, BATTERY, SUB-MENUS)
enter UP UP ESC DOWN UP ESC UP, then navigate to the dealer menu and press enter.
For liquid cooled models a level 2 dealer code can be entered, ESC UP UP DOWN DOWN ESC ESC, then navigate to 
the dealer menu and press enter.

# Modbus Protocol
genmon talks to the Generac Evolution and Nexus controllers with Modbus RTU over the RS-232 serial port (or over a network with a [serial over IP device](https://github.com/jgyates/genmon/wiki/Appendix-F----Serial-over-IP)). Only two Modbus functions are used with these controllers: Read Holding Registers (0x03) and Write Multiple Registers (0x10). The default Modbus address is 9d (hex).

The protocol is in genmonlib/mymodbus.py (ModbusProtocol); the CRC is calculated with the external python module crcmod. The Evolution 2.0 controller can refuse requests until it is sent an unlock sequence: genmonlib/modbus_evo2.py (ModbusEvo2) sends it when the controller keeps answering with the Modbus Acknowledge exception. See [Appendix A](https://github.com/jgyates/genmon/wiki/Appendix-A---Design#controllers-and-protocols) for how the protocol classes fit together.

Other controllers also use Read Coils (0x01), Read Input Registers (0x04) and the file record functions (0x14, 0x15). The H-100, G-Panel and Power Zone controllers read their logs as file records.

# Modbus Registers
The Evolution and Nexus registers are documented in the code, in genmonlib/generac_evolution.py (the Evolution class):

  - BaseRegisters - The registers read over and over, with their length in bytes. They hold the general information about the generator (engine hours, voltages, exercise time, firmware versions, ...). Most are read only.
  - PrimeRegisters - Registers read more often (after every few base registers) since they hold the state of the generator: alarm and status, switch state, utility voltage, last alarm code. These are read only.
  - Log registers - Evolution controllers have three logs (Alarm, Start / Stop and Service), Nexus controllers two (Alarm and Start / Stop). Each log holds 50 entries, read from a range of registers (e.g. ALARM_LOG_STARTING_REG and ALARM_LOG_STRIDE at the top of the file). The logs are read at startup and again when the alarm and status register (0001) changes.
  - Writes - Remote commands (start, stop, transfer, front panel buttons) are written through two index registers (0004 holds the value, 0003 the register to write; see WriteIndexedRegister). The exercise time, quiet mode and the controller's date and time have their own functions (SetGeneratorExerciseTime, SetGeneratorQuietMode, SetGeneratorTimeDate).

The Power Zone 200 is also handled by the Evolution class, see [Appendix T](https://github.com/jgyates/genmon/wiki/Appendix-T-Generac-Power-Zone-200-Information). The other controllers have their own files:

  - H-100 and G-Panel: genmonlib/generac_HPanel.py, see [Appendix G](https://github.com/jgyates/genmon/wiki/Appendix-G-Generac-H-100,-G-Panel-and-PowerZone-Controllers)
  - Power Zone Pro: genmonlib/generac_powerzone_pro.py, see [Appendix G](https://github.com/jgyates/genmon/wiki/Appendix-G-Generac-H-100,-G-Panel-and-PowerZone-Controllers)
  - Custom controllers (Kohler, Cummins, Deep Sea, ...): a JSON file in data/controller lists the registers, see [Appendix N](https://github.com/jgyates/genmon/wiki/Appendix-N-Genmon-Supporting-Other-Controller-Types)

To see the register values genmon reads from your controller, open the Modbus page of the web interface or use the "registers" command. Submit Registers in the web interface emails them to the developer. To read registers directly, use [modbusdump.py](https://github.com/jgyates/genmon/wiki/1----Software-Overview#otherappsmodbusdumppy) with genmon stopped.

# Useful links

[Modbus Spec](http://www.modbus.org/docs/Modbus_Application_Protocol_V1_1b.pdf) - Contains the Modbus specification. This is useful if you are not familiar with Modbus. 

[Online Modbus Parser](http://modbus.rapidscada.net/) - This site was useful when debugging the CRC calculation.

[Air Cooled Diagnostic Repair Manual](https://www.generator-parts.com/manuals/home-standby/0H9172.pdf) - Contains a lot of great info regarding the generator. 

[Liquid Cooled Diagnostic Repair Manual](http://www.structuralglass.com/transfer/Diagnostic_repair_manuel.pdf) - - Contains a lot of great info regarding the generator. This doc is a little dated as it supports the Nexus controller instead of the Evolution controller, however a fair amount of the info is still relevant.

***
