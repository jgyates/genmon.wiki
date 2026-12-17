# Genmon Supporting Other Controller Types

Beginning with genmon V1.17.0, to support other types of generator controllers the software supports an extensible architecture that will allow for additional controllers to be defined in a JSON format file based on modbus registers and numeric and bit definitions within the modbus registers. If new controllers are defined, please submit them to the project. New JSON files can be added to genmon/data/controllers and the advanced settings page will display them as a configuration option. To use an existing custom controller:

1) Set "Controller Type" to "custom" on the Advanced Settings page
2) Select the custom controller type from the "Custom Controller Config File" setting on the Advanced Settings page
3) Set the "Modbus slave address" to the modbus address used by the controller to communicate with genmon.

Some controllers, like the Briggs and Stratton GC-1032 may required additional settings to change on the controller. See [this page for more details](https://github.com/jgyates/genmon/wiki/Appendix-P-Briggs-and-Stratton-Controller-Information).

Details on MEBAY setup can be found on [this page](https://github.com/jgyates/genmon/wiki/Appendix-R---MEBAY-Controller-with-RS-485).

## Currently Supported via the Custom Controller Interface:

| Controller | JSON File | Description |
|---|---|---|
| Evolution Liquid Cooled  | [Evolution_Liquid_Cooled.json](https://github.com/jgyates/genmon/blob/master/data/controller/Evolution_Liquid_Cooled.json) | Generac Evolution Liquid Cooled (Diesel)|
| Deep See Electronics Genset Controller | [Deepsea_controller.json](https://github.com/jgyates/genmon/blob/master/data/controller/Deepsea_controller.json) | https://www.deepseaelectronics.com/genset |
| Briggs & Stratton GC-1032 Controller | [Briggs_Stratton_GC-1032.json](https://github.com/jgyates/genmon/blob/master/data/controller/Briggs_Stratton_GC-1032.json) | https://www.briggsandstratton.com/na/en_us/products/home-generators.html |
| Generac PowerZone 410 Controller | [Power_Zone_410.json](https://github.com/jgyates/genmon/blob/master/data/controller/Power_Zone_410.json) | https://www.generac.com/Industrial/GeneracIndustrialPower/media/library/A0001371117.pdf |
| ComAP Controller | [ComAp.json](https://github.com/jgyates/genmon/blob/master/data/controller/ComAp.json) | https://www.comap-control.com/products/controllers/ . Tested with [ComAP IG-NT](https://www.comap-control.com/products/controllers/paralleling-gen-set-controllers/inteligen/inteligen-nt/) |
| Kohler APM603  | [Kohler_APM603.json](https://github.com/jgyates/genmon/blob/master/data/controller/Kohler_APM603.json) | https://powersystems.kohlerenergy.com/en/product/apm603|
| Kohler APM402 / Decision-Maker 3000 | [Kohler_APM402.json](https://github.com/jgyates/genmon/blob/master/data/controller/Kohler_APM402.json) | [Operation Manual](https://techcomm.kohler.com/techcomm/pdf/tp6694.pdf). Register map from Kohler TP-6113, section 6. Default controller serial settings are modbus address 1 at 19200 baud. Not yet validated on hardware, see the notes below.|
| MEBAY DCxx  (DC04-DC90) | [MEBAY_DCxx.json](https://github.com/jgyates/genmon/blob/master/data/controller/MEBAY_DCxx.json) | [MEBAY DC4x, DC5x, DC6x, DC7x, DC8x and DC9x](https://mebay.cn/#/index/product_display/list?sign=product_display&id=39&level=1&random=7)|
| SmartGen HGM40x0 | [SmartGen_HGM4000.json](https://github.com/jgyates/genmon/blob/master/data/controller/SmartGen_HGM4000.json) | [SmartGen HGM40x0 Series](https://www.smartgen-america.com/catalog/products/genset-controllers/)|
| Basler DGC 2020HD | [Basler_DGC_2020HD.json](https://github.com/jgyates/genmon/blob/master/data/controller/Basler_DGC_2020HD.json) | [Product Page](https://www.basler.com/product/dgc-2020hd-digital-genset-controller/). See [this page](https://github.com/jgyates/genmon/wiki/Appendix-U-Basler-DGC-2020HD-Controller) for setup details.|
| Cummins PowerCommand PCC1302 (PowerCommand 1.x) | [Cummins_PCC1302.json](https://github.com/jgyates/genmon/blob/master/data/controller/Cummins_PCC1302.json) | Used on many Cummins C-series standby generators. Register map from Cummins A029X159 (Modbus Register Mapping), section 12. Modbus address 1, 9600 baud, even parity. Monitoring only. See the notes below.|

### Kohler APM402 / Decision-Maker 3000 Notes

The [Kohler_APM402.json](https://github.com/jgyates/genmon/blob/master/data/controller/Kohler_APM402.json) file supports both the APM402 and the Decision-Maker 3000 (the same controller, renamed APM402 in 2018). The controller is identified by register 409999 (75 = APM402, 37 = Decision-Maker 3000). This support was created from the Kohler TP-6113 register map and has not yet been validated on a generator. If you test it, please report your results. Things to check:

* The modbus address and baud rate on the controller are set with Kohler SiteTech. The defaults are address 1 and 19200 baud. Set the matching serial rate and modbus address in genmon on the Advanced Settings page.
* TP-6113 lists registers using 6 digit numbers (e.g. 401100). The JSON file converts these to modbus addresses by subtracting 400001 (e.g. 401100 is read at 0x044b). This is the same convention used by the Kohler APM603. If no values read correctly, this offset is the first thing to check, e.g. read register 0x270e (should return 75 or 37) with [modbusdump.py](https://github.com/jgyates/genmon/wiki/1----Software-Overview#otherappsmodbusdumppy).
* 32 bit values (voltages, currents, power, run hours, the active alert list) are read least significant word first. If 32 bit values look about 65536 times too large, change every `"swapwords32": true` entry in the JSON file to `false`.
* Alarms are decoded from all 50 entries of the controller's active alert list. Warning, fault and shutdown events are displayed as alarms; notice events (Generator Running, System Ready, EPS Supplying Load, etc.) are displayed in Generator Status.
* The switch state is Auto unless a "Not In Auto" alert is active, in which case it displays Off (engine stopped) or Manual (engine running).
* Remote commands (start / stop / reset) are not supported. The controller command register requires a seed and hash that are not documented in TP-6113.
* TP-6113 does not document registers for the L2-L3 and L3-L1 voltages, the L3-N voltage or the L3 current, so only L1 / L2 values and averages are displayed.

### Cummins PowerCommand PCC1302 Notes

The [Cummins_PCC1302.json](https://github.com/jgyates/genmon/blob/master/data/controller/Cummins_PCC1302.json) file supports the Cummins PowerCommand PCC1302 (PowerCommand 1.x family) over Modbus RTU on the controller's RS-485 port. This is the controller used on many Cummins C-series standby generators, often with a PC500 / PC550 gateway. It was tested on a 36 kW natural gas C36N6 (208 V three phase). The register map is from Cummins document A029X159 (Modbus Register Mapping, Issue 26), section 12 "PCC 1301/PowerCommand 1.x/PS0500 Modbus Register Map".

* **Wiring:** PCC1302 TB15-3 = A (+), TB15-4 = B (-), TB15-1 = common. The twisted pair that went to a PC500 / PC550 gateway can be reused.
* **Settings:** on the Advanced Settings page set Controller Type to custom, Custom Controller Config File to Cummins_PCC1302.json, Modbus slave address to 01, Serial Data Rate to 9600 and Serial Parity to Even (in genmon.conf, `serial_parity = Even`; genmon 2.0.4 and later also accept 2).
* **Generator ratings:** the rated voltage, frequency (50 / 60 Hz) and phase (single / three) are read from the controller (registers 43000-43002), so the Rated Frequency and Generator Phase settings are not used. The controller has no registers for rated kW, RPM or battery voltage, so set Nominal RPM (1800 for a 60 Hz C-series set, 1500 for 50 Hz), Maximum kW Output and Nominal Battery Voltage (12 or 24) on the Settings page. The gauges are scaled from these values.
* **Displayed values:** switch state (Off / Auto / Manual), engine state (Ready / Precrank / Ramp / Running), active fault code and type, NFPA 110 and extended annunciation conditions, line to neutral and line to line voltages, phase and average currents, kVA, power (kW, see below), frequency, RPM, battery voltage, oil pressure, coolant temperature, run hours, number of starts, the controller's exercise scheduler status and the controller clock.
* **Power (kW):** the PCC1302 does not report kW or power factor, only kVA (in whole kVA). In genmon 2.0.4 and later, power is calculated from the voltage and current and is shown on the Status page, in a Power Output gauge, in the power log and in the power graph on the dashboard. For a single phase generator it is V(L1-L2) x (I1 + I2) / 2, with no power factor. For a three phase generator it is &radic;3 x average line to line voltage x average current x power factor. The power factor is 0.9 unless you set another value in genmon.conf, in the `[GenMon]` section, for example `power_factor = 0.85` (restart genmon after the change). There is no Settings page field for it. Because the power factor is a fixed value, the calculated three phase power is an estimate: a load that is mostly resistive (heaters, lights) is closer to 1.0, a load with many motors is lower.
* **Rated values on the Maintenance page:** Alternator Nominal Voltage, Nominal Frequency, Phase and Connection Type (delta / wye) come from registers 43000-43003. If the controller does not answer these registers, genmon uses the Rated Frequency and Generator Phase settings (and the nominal line voltage setting) instead, and the Alternator Nominal Voltage and Connection Type lines are not shown.
* **Oil pressure:** A029X159 lists register 40062 as kPa; genmon reads it as psi x 0.1. On the tested generator the value is fixed: 68.2 psi whenever the engine runs and 6.2 psi when it is stopped, whatever the engine temperature or load. The dealer confirmed that generator has an oil pressure switch, not a sender, so the controller reports two fixed values and the reading is not a measurement. On a generator with an oil pressure sender the units have not been confirmed yet (psi x 0.1 or kPa). If you have one, please report what genmon shows next to a mechanical gauge reading.
* **NFPA 110 "Genset Supplying Load":** the controller appears to set this condition only when it gets a load signal, normally from the transfer switch. On the tested generator only the start / stop wires run between the transfer switch and the generator, and it was never shown: "Genset Running" was shown while the generator carried the load.
* **Clock:** the controller clock is 12 hour and has no AM / PM register, so the generator time does not show AM or PM. If the generator time shows January 1, 2000 1:00:00, the controller clock has not been set. genmon does not set the PCC1302 clock; see the Cummins documentation for your controller or ask your dealer.
* **Monitoring only:** remote start / stop, fault reset, the E-stop register and setting the controller clock are not supported. These registers are writable on the PCC1302 and can stop the generator or change its settings, so they were left out on purpose.
* The controller accepts reads of 1 to 16 registers, and rejects a read that includes an address it does not implement, so each register is read on its own.

## Remote Commands
Some controllers have remote commands for things like resetting alarms and remotely starting and stopping the generator. In some cases this functionality has been added to the custom controller configuration. Some controllers, for example the ComAp controller, require these commands to be enabled by the user via the controller interface before they can be used. If remote commands do not work on your controller, the consult your controller documentation.

## How to Create Support for Additional Controllers

### Know the modbus addresses
Use the [modbusdump.py](https://github.com/jgyates/genmon/wiki/1----Software-Overview#otherappsmodbusdumppy) program in the OtherApps folder to validate either serial or serial over TCP communications with the controller. If you do not know the modbus address the controller uses you can potentially use this program to help determine the modbus address used. The genmon software will need to know the modbus address. Once you have added support via a JSON file or if you are using an exiting JSON file, set the controller modbus address on the Advanced Settings page.

### Obtain the modbus register definitions for your controller.
Using this information you can create a JSON format file that can be added to the project that will allow the generator to be supported with genmon. Note that complex manipulation of modbus register data is not supported with this method so displaying log files or operations that deal with time and date are not supported using the JSON method at this time. The JSON file format syntax is listed below.

## Enable the Custom Controller Type

***Enable the Custom Controller Type*** - To enable the support for a user defined controller, modify the following entry to your /etc/genmon/genmon.conf file or change this value from the advanced page in the web interface.

    controllertype = custom
    import_config_file = filename.json

where filename.json is a JSON formatted file (see below) in the genmon/data/controller directory. **Note**: These values can be set from the advanced settings page. 

## The Process of Creating a New Controller Support within Genmon

Typically there are a few steps involved in creating new genmon support for a modbus based controller. 

1) Obtain the modbus register definitions documentation
2) Use the program [modbusdump.py](https://github.com/jgyates/genmon/wiki/1----Software-Overview#otherappsmodbusdumppy) to get a dump of the modbus registers.
3) Create a JSON file describing the registers as described in this document. Note: the project maintainer can help with this step if needed.
4) Testing genmon with the JSON file with the controller

## Modbus Communications

To facilitate communication differences is some controllers the following settings are available if the default values of 9600,N,8 and 1 are not compatible with your controller: 

* Optionally, enable "Use Modbus FC4 instead of FC3" on the Advanced Setting page - This allows the use of modbus function 4 instead of function 3 to read modbus registers (Used for Briggs and Stratton controllers)
* Use serial over network connections instead of direct serial connections. This includes [Modbus TCP and serial over IP variants](https://github.com/jgyates/genmon/wiki/Appendix-F----Serial-over-IP)
* Optionally, set the serial parity with the Serial Parity setting on the Advanced Settings Page of the web interface, or edit the /etc/genmon/genmon.conf file and add an entry named 'serial_parity' set to Even or Odd (1 for odd and 2 for even also work). Set it to None, or remove the entry, for no parity
* Optionally, Edit the /etc/genmon/genmon.conf file and add an entry named 'serial_one_point_five_stop_bits' and set it to True to use 1.5 stop bits. Remove the entry or set it to False for 1 stop bit
* Optionally, Edit the /etc/genmon/genmon.conf file and add an entry named 'serial_rate' and set it to the serial data rate (i.e. 115200, 19200, etc_ if using serial communications (not TCP). Only do this if the rate is something other than 9600 baud. The default rate is 9600. You can also change this setting on the Advanced Settings Page of the web interface. Older versions of this page used an entry named 'serial_baud_rate'; it is still read if 'serial_rate' is not set, but 'serial_rate' takes priority.

## JSON File Syntax

***NOTE: Before you start to develop an new JSON file for a generator that is not currently supported, the first thing to do is to make a copy and rename an existing JSON file and change the name of the "controller_name" entry in the file. If you do not  change the name of the file your changes will be overwritten when the software is updated.***

The file format is standard JSON format. The file can be validated using an online JSON format checker like [this one](https://jsonlint.com/). If the format does not conform to the JSON standard genmon will not load properly.

The file contains a single JSON object. Within the objects are several other objects. Presently there are no nested objects past the first level objects supported. The high level objects supported are:

* "controller_name" - *REQUIRED*. The name displayed for the controller in the software
* “rated_max_output_power_kw" - This can be an Integer value. For example a 22kW system would use 22 for this value. This value can be specified in the JSON file, read from a modbus register or set via the Genmon settings page. See below for details.
* “rated_nominal_voltage" - Integer value. This is typically 240 for US singled phase. For three phase put the maximum voltage of the combined phase. This value is used to set the gauge markings. This value can be specified in the JSON file, read from a modbus register or set via the Genmon Advanced Settings page. See below for details.
* "rated_nominal_rpm” - *REQUIRED*. Integer value, typically 1500, 1800, 3000 or 3600. This value can be specified in the JSON file, read from a modbus register or set via the Genmon settings page. See below for details.
* "rated_nominal_freq" - *REQUIRED*. Integer value. Typically 60 or 50. This value can be specified in the JSON file, read from a modbus register or set via the Genmon settings page. See below for details.
* "nominal_battery_voltage" - *REQUIRED*. Integer value. Typically 12 or 24. This value can be specified in the JSON file, read from a modbus register or set via the Genmon settings page. See below for details.
* "generator_phase" - *REQUIRED*. The phase of the generator (i.e. 1 or 3). This is an integer value. This value can be specified in the JSON file, read from a modbus register or set via the Genmon Advanced Settings page. See below for details.
* "holding_registers"  - an object of registers and the second parameter describing the register. The first parameter is the register address and must be a 4 digit hex values. At a minimum the second parameter must be an integer specifying the length of each register although additional information can be specified such as a text description of the register. Each register length must be multiples of 2. For additional data in the user interface the second parameter can be a nested object that contains "length" and "text". The "holding_registers" dict must contain all the holding registers that are read by the software. Registers that are written are not required to be in this object. If another object in the JSON file references a holding register to read, it must be defined in this object. These registers are read using the modbus read multiple register command (modbus function 3). 
* "coil_registers" - an object of registers representing the registers of the modbus holding registers (modbus function 1). Coil register are implemented in the modbus standard as a binary value (on or off / 1 or zero). This object is formatted like "holding_registers". The only differences are that this object represents the modbus coil registers used and the length of each coil register must be 1. If another object in the JSON file references a coil register to read, it must be defined in this object. 
* "input_registers" - an object of registers representing the registers of the modbus holding registers (modbus function 4). This object is formatted like "holding_registers". The only difference is that this object represents the modbus input registers used. If another object in the JSON file references an input register to read, it must be defined in this object. 
* "settime" - This optional object allows the date and time to be written to the controller. Genmon can sync the controller time to the time on the system running genmon and optionally make changes for daylight savings time if enabled in the settings. This object contains a list named "command_sequence" that contains descriptions of the hour, minute, month, year, day along with what modbus registers should be written. See the [./genmon/data/controller/Evolution_Liquid_Cooled.json](https://github.com/jgyates/genmon/blob/master/data/controller/Evolution_Liquid_Cooled.json) example for details.

NOTE: holding_registers or input_registers or both are required.

In addition to integer values the values of “rated_max_output_power_kw", “rated_nominal_voltage", "rated_nominal_rpm”, "rated_nominal_freq", "nominal_battery_voltage", and "generator_phase" can alternatively be a JSON object defining a register value (see examples in the repository). For example: 

```json
    "rated_max_output_power_kw":  {
        "reg": "0054",
        "mask": "7f00",
        "multiplier": 0.00390625,
        "type": "int",
        "title": "Nominal kW"
      }
```

If the values “rated_max_output_power_kw", “rated_nominal_voltage", "rated_nominal_rpm”, "rated_nominal_freq", "nominal_battery_voltage"  can be set to non integer values, then the values for nominal kW, nominal line voltage, RPM, frequency and battery voltage will be used from the settings and advanced settings pages. For example if the JSON file looks like this:

```json
    "nominal_battery_voltage": "Unknown"
```

then the value for nominal battery voltage will be set via the Advanced page.

The following JSON objects define logic conditions that can be performed on the resulting modbus data. All of the following objects consist of a single list of one or more condition objects. Some lists are evaluated as a single logic operation with multiple conditions (e.g. switch_state) and others are a list of multiple logic operations (e.g. status). A condition object is defined as a JSON object with the following members:

  * "reg" - modbus register. This value must be included in either holding_registers, input_registers or coil_registers and it's length is also defined there. This value is a 4 digit string formatted as a hex number (e.g. "01fe")
  * "reg_type" - If excluded, the default value is "holding". The other options are "input" or "coil". This specifies the type of modbus registers. Valid types are:
      * "holding" - (default) Specifies a holding register. Reads use modbus function 0x03, writes use modbus function 0x10
      * "input" - Specifies an input (read only) register.  Reads use modbus function 0x04
      * "coil" - Specifies a coil register. Coil registers are read / write. When writing the value must be either a zero or a non zero value. Modbus function 0x0f is used for writing. Reads used modbus function 0x01, Writes use modbus function 0x0f
      * "singleholding" - Specifies writing a holding register but uses modbus function 0x06
      * "singlecoil" - Specifies writing a coil register but uses modbus function 0x05
      * "config" - The "config" entry denotes a read from the parameter config file (genmon.conf). If "config" is specified the "reg" entry becomes the config file parameter name. See the [Briggs Stratton config](https://github.com/jgyates/genmon/blob/master/data/controller/Briggs_Stratton_GC-1032.json) for an example. When using "config" for "reg_type" the "type" field can only be "int", "float", "bool" or "ascii".
      * "script" - If script is specified, then "reg" is the filename (without the path) of a python script to executed instead of writing a modbus register (only used with writing modbus registers via the "command_sequence"). The [section below](https://github.com/jgyates/genmon/wiki/Appendix-N-Genmon-Supporting-Other-Controller-Types#buttons) on "buttons" 
      
  * "title" - A Title for the object. For single logic operations the name of the object is the same. For multiple operations the name is unique for each object in the list.
  * "type" - The describes the type of interpretation on the modbus data. Valid entries for this field are:
     * "bits" - The modbus value is AND-ed with the mask. If the result is equal to the "value" field, the the "text" field is displayed.
     * "int" - Integer value. The modbus value is AND-ed with the mask and the resulting integer value is returned.
     * "float" - Float value. Both "float" and "int" types can use the following modifiers: "exec", "multiplier", "shiftleft" and "shiftright". 
     * "bool" - Similar to "bits" except evaluated to zero (False) or non zero (True)
     * "regex" - If the regex type is specified a "regex" field is used. The "regex" field contains a regular expression string (e.g. "^(1[0-9a-f]|[1-9a-f])$") to compare against the modbus results. The modbus results are stored in a hex string (e.g. "00a4"). If the regular expression evaluation is a match the "text" field is returned. Nothing is returned if the regular expression is evaluated to False unless a "default" value is specified.
     * "list" - This denotes that a JSON list of other types listed is used. 
     * "ascii" - This denotes an ASCII string or a series of ASCII characters.
  * "mask" - This is a string representing a hex number. A logical AND operation is performed between the mask value value and the value read from the modbus register. The result of this is used to get the end value of the modbus register. This "mask" allows bits that are zero to be ignored in further calculations.
  * "value" - Used for type "bits", see above
  * "temperature" - if the value is an "int" or "float" this optional value can be "celsius" or "fahrenheit". This value will be converted, if necessary based on the "Use Metric Units" global setting.
  * "text" - The text string returned if type "bits" or type "regex" result in a True state. "text is also used with the "default" modifier in "list" and "object_int_index" types.
  * "sensor" - Used for gauge and sensor objects. Defines the type of sensor. Valid sensor types are: batteryvolts,linevolts,current,power,frequency,rpm,fuel,level,position,temperature,pressure,powergraph. These values determine the type of gauge or graph displayed. Only one powergraph is supported.
  * "nominal" - Used for gauge and sensor objects. Defines the nominal value of a gauge.
  * "multiplier" -  a value that multiplied by the modbus value. This modifier can be applied to "int", "float" (pre float conversion), "object_int_index" (before being used as an index). If you need to shift values that are formatted as hex you can use decimal multipliers, for example a multiplier of 0.00390625 is the same as 1/256 or dividing by 0x100 hex or shifting right by 8 bits). This operation is performed before conversion to an int, float, etc.
  * "shiftright" - shifts the modbus register right by the specified number of bits. This operation is performed before conversion to an int, float, etc.
  * "shiftleft" - shifts the modbus register left by the specified number of bits. This operation is performed before conversion to an int, float, etc.
  * "swapwords32" - for 32 bit values (2 consecutive 16 bit registers), the values of the two 16 bit words will be swapped (e.g. 01234567 -> 456701234)
  * "round" - this modifier, when used with type "float" will round to the number of decimal places. See the [./genmon/data/controller/ComAp.json](https://github.com/jgyates/genmon/blob/master/data/controller/ComAp.json) example for details.
  * "ieee754" - This modifier can be applied to type "float". It will convert a given unisnged input to and IEEE-754 floating point value. "ieee754" can be "half" (16 bits), "single" (32 bits), or "double" (64 bits).
  * "separator" - If type "list" is used then a "separator" value can be used to join the items in the list into a string, separated by the character specified in this entry. See the file [./genmon/data/controller/Evolution_Liquid_Cooled.json](https://github.com/jgyates/genmon/blob/master/data/controller/Evolution_Liquid_Cooled.json) 
  * "format" - For list values, elements in the list can contain a format string (e.g. "%02d") in order to format values like minutes or seconds in time formats. The entire list can also be use the "format" modifier. See the file [./genmon/data/controller/Evolution_Liquid_Cooled.json](https://github.com/jgyates/genmon/blob/master/data/controller/Evolution_Liquid_Cooled.json) 
  * "exec" - This modifier will allow a string representing python code to be executed. The python code must store the results in a local variable named 'exec_out'. This modifier can be used with "int", "float", "list". For an example, see the file [./genmon/data/controller/Evolution_Liquid_Cooled.json](https://github.com/jgyates/genmon/blob/master/data/controller/Evolution_Liquid_Cooled.json) 
  * "include" - This modifier will include entries from the a base object named "include". See the [./genmon/data/controller/ComAp.json](https://github.com/jgyates/genmon/blob/master/data/controller/ComAp.json) example for details.
  * "prepend_text" - If the value output is a string for a given object, the text specified by this entry will be prepended to the output.
* "object_int_index" - This denotes an integer that is a look up into a specified object. See the [./genmon/data/controller/Evolution_Liquid_Cooled.json](https://github.com/jgyates/genmon/blob/master/data/controller/Evolution_Liquid_Cooled.json) example for details.
* "object_bit_index" - This allows a bit position of an integer to define a state. For a given object multiple states can be active. See the [./genmon/data/controller/ComAp.json](https://github.com/jgyates/genmon/blob/master/data/controller/ComAp.json) example for details.
* signed16 or signed32 - These operators can be applied to a type "int" and will convert the integer to a signed 16 or 32 bit integer if the value is true. See the file [./genmon/data/controller/Power_Zone_410.json](https://github.com/jgyates/genmon/blob/master/data/controller/Power_Zone_410.json) 
* "default" - For single logic operations or lists. If a condition is evaluated as false, or a list has a length of zero then this value is returned.true, otherwise the objects "text" field will be used.
* "disable" - This is a JSON object that can be a member of a parent object. If the "disable" object evaluates to True then the parent object is disabled. The [MeBay controller](https://github.com/jgyates/genmon/blob/master/data/controller/MEBAY_DCxx.json) shows the use of this object
* "filter" - This is a JSON object that can be a member of a parent object. If the "filter" object allows registers to be filtered for processing before being sent to genmon. The [MeBay controller](https://github.com/jgyates/genmon/blob/master/data/controller/MEBAY_DCxx.json) shows the use of this object.

The following are the types of single condition lists (i.e. only one item in each list of objects is evaluated as true):

* "switch_state" - *REQUIRED*. Defines the conditions of the switch state.
* "alarm_active" - (optional) Defines if an alarm is active. This is just an indicator if an alarm is active, not a specific alarm type.
* "basestatus" = (optional) This value is used by the web interface to color the menus based on the state of the generator. If present, tt must return one of the following string values: ALARM, SERVICEDUE, EXERCISING, RUNNING, RUNNING-MANUAL, OFF, MANUAL or  READY

The following are the types of multiple condition lists (i.e. all true entries are included in the returned status):
* "status" - *REQUIRED*. This list of objects determines the data displayed on the Status page of the web interface.
* "maintenance" - *REQUIRED*. This list of objects determines the data displayed on the Maintenance page of the web interface.
* "alarm_conditions" - *REQUIRED*. Defines the different types of alarms.
* "generator_status" - Defines the generator status. This object is optional. For some controllers only switch_state and engine_state are needed.
* "engine_state" - *REQUIRED*. Defines the state of the engine.

Other types of objects:
* "gauges" This list of objects defines the gauges displayed and the modbus values displayed.
* "power" - Optional. This is defines the power output in kW. This is required to use the power log and estimated fuel consumption.
* "fuel" - Optional. This defines the fuel level as a percentage. If this object is included then a fuel gauge will be added to sensors.
* "run_hours" - This defines the run hours as an integer or float. This value provides the default run hours for the Service Journal.
* "buttons"  Optional. This list of objects defines the buttons displayed on the maintenance page and the modbus write commands that are issued if the button is pressed.
* "linevoltage" - Optional. Utility line voltage. This value is used for determining when an outage occurs.
* "outputvoltage" - Optional. Generator output voltage. This value is used if using external Current Transformers (CTs) to provide power. The current reading from the CT along with the generator output voltage is used to convert to power (assuming power is not provided by the controller registers)
* "thresholdvoltage" - Optional. Can be an integer value or a JSON object defining a modbus register. This defines the line voltage level that signals the beginning of an outage
* "pickupvoltage" - Optional. Can be an integer value or a JSON object defining a modbus register. This defines the line voltage level that signals the end of and outage
* "datetime" - Optional. This is an object that describes the generator date and time. This can be in any format, but typically this is in "DayOfWeek Month DayofMonth, Year Hour:Min 
* "log_registers" - Optional. This object describes a range of registers that contain logs (e.g. alarm, run and service logs). This entry instructs genmon to read the described registers. The "logs" entry describes how the registers are displayed on the logs page in the user interface. See the file [./genmon/data/controller/Evolution_Liquid_Cooled.json](https://github.com/jgyates/genmon/blob/master/data/controller/Evolution_Liquid_Cooled.json)
* "logs" - Optional. This object describes how the log registers are displayed on the Logs page in the user interface. See the file [./genmon/data/controller/Evolution_Liquid_Cooled.json](https://github.com/jgyates/genmon/blob/master/data/controller/Evolution_Liquid_Cooled.json) 
* "identity" - Optional. This is a register used to help identify the controller with a unique signature in the modbus registers. See the file [./genmon/data/controller/Power_Zone_410.json](https://github.com/jgyates/genmon/blob/master/data/controller/Power_Zone_410.json) 
* "maintenance_due" - Optional. This object will evaluate to a returned string if maintenance is due, otherwise it will return nothing. See the file [./genmon/data/controller/Power_Zone_410.json](https://github.com/jgyates/genmon/blob/master/data/controller/Power_Zone_410.json) 
* "model" - This optional object allows for a customized (based on modbus registers) generator controller model string to be displayed within genmon. [MeBay controller](https://github.com/jgyates/genmon/blob/master/data/controller/MEBAY_DCxx.json) shows the use of this object.

***Outage log***: The outage log is enable if linevoltage, thresholdvoltage and pickupvoltage are defined.

### gauges

The gauges member of the JSON object is an array of objects. Each object in the array represents a gauge or graph.

```json
    "gauges": [
      {
          "reg": "0405",
          "mask": "ffff",
          "multiplier": 0.1,
          "type": "float",
          "title": "Battery Voltage",
          "units": "V",
          "sensor": "batteryvolts",
          "nominal": 24,
          "values": [0, 8, 10, 34, 36, 44],
          "maximum": 44
      },
      {
          "reg": "0424",
          "mask": "ffff",
          "multiplier": 1,
          "type": "int",
          "title": "Utility Voltage",
          "units": "V",
          "sensor": "linevolts",
          "nominal": 240
      },
      {
          "reg": "0408",
          "mask": "ffff",
          "multiplier": 1,
          "type": "int",
          "title": "Output Voltage",
          "units": "V",
          "sensor": "linevolts",
          "nominal": 240
      }
```

The 'sensor' member of each gauge in the list must be one of the following values: batteryvolts, linevolts, current, power, frequency, fuel, level, position, temperature, pressure, powergraph, rpm or wifi.

For a sensor of type "batteryvolts", "linevolts", "power"/"powergraph" or "frequency", the the nominal value is "Unknown" then the unknown value will attempt to be substituted for "nominal_battery_voltage", "rated_nominal_voltage", “rated_max_output_power_kw" or "rated_nominal_freq". If type "current"  has a nominal value of "Unknown" then rated_nominal_voltage and “rated_max_output_power_kw will be used to calculate the rated current.

There can only be one gauge with a sensor value of 'powergraph'. The register value of the 'powergraph' must correspond to the power output power of the generator.

The members of each gauge object provide information that helps the software display the gauge data properly. The 'reg', 'mask', 'multiplier' and "type" properties are defined above. The 'units' and 'title' are used to mark the units and label assigned to the gauge. The 'sensor' value is used to set the markings on the graph. The 'nominal' and 'maximum' values along with the 'values' array can override some of the default values for each sensor type to help customize the gauge display for situations where the default values are not appropriate.

### buttons

```json
    "buttons" : [
      {
          "onewordcommand" : "stop",
          "title" : "Stop Mode",
          "command_sequence" : [
                                 {
                                   "reg": "1008",
                                   "value": ["8B", "74", "74", "8b"]
                                 }
                               ]
      },
      {
          "onewordcommand" : "auto",
          "title" : "Auto Mode",
          "command_sequence" : [
                                 {
                                   "reg": "0004",
                                   "value": "0000"
                                 },
                                 {
                                   "reg": "0003",
                                   "value": "0001"
                                 }
                               ]
      }
  ```

  The 'buttons' object defines a list of objects. Each object in the list is a command that can be issued by the software. Each command object in the list has three objects:

  * 'onewordcommand' - used internally by the software to identify the command. This must be a single word (no spaces) and be unique in the list of buttons.
  * 'title' - This defines the text on the button that is displayed on the Maintenance page in the web interface.
  * 'command_sequence' - This is a list that defines write commands that are sent to the controller. The list must have at least one object. Each object in the list defines a single modbus write command. The 'reg' member of each command object contains a hex string that represent the modbus address to write using modubs Write Multiple Registers (0x10) command. This register value does not have to be in the 'holding_registers' object listed above since this register is written, not read. The 'value' item in each command object can either be a decimal value (i.e. no quotes) or a quoted hex string (e.g "8b"). The 'value' item can also be a list of decimal or quoted hex strings. The list is used to force the command to be issued in one modbus command (i.e. write multiple registers with more than one 16 bit value written at a time). If the non-list version is used and multiple commands are in the 'command_sequence' each command will be issued back to back, but not as a single modbus transaction. This flexibility is offered since some controllers expect the commands to be issued in different write sequences.
  * Each entry in the 'command_sequence' list will represent a command. Each command_sequence entry has a length of the modbus value written. The default is 2, but can be valid modbus transaction lengths (i.e multiples of 2) if "length" is included in the command_sequence entry.
  * Each entry in the 'command_sequence" can have a "format" entry with a python format string (e.g. "%04x5555")
  * If the length is greater than 2 the "format" entry can be used to ensure the length of the output is adequate if a multi-register write is desired. See the [MEBAY_DCxx.json](https://github.com/jgyates/genmon/blob/master/data/controller/MEBAY_DCxx.json) for details.
  * Rather than writing to a modbus register, the button can call a python script to be executed. Examples of that are contained in the example [here](https://github.com/jgyates/genmon/wiki/Appendix-C--Interfacing-Generator-Monitor-to-External-Applications#adding-buttons-to-the-maintenance-page). To enabled the functionality you must have the "reg_type" of the command_sequence entry set to "script" and the "reg" value set to the python script file name (without the path). The script must reside in the ~/genmon/data/commands/script folder. Note that buttons can be added via the "import_buttons" config file entry or in the custom controller JSON file. In general it is better to add buttons that use an python script via the "import_buttons" and buttons that write modbus registers via the custom controller JSON method as this lends better support for project maintenance and updates.

  If a button needs to have a user specified parameter then you can use a modified version of command_sequence entries. An user input will be provided on the Maintenance page of the web interface if and entry in the command sequence does not have a "value" but instead has an "input_title" and "type" entries. See the comments in the file [./genmon/data/controller/Evolution_Liquid_Cooled.json](https://github.com/jgyates/genmon/blob/master/data/controller/Evolution_Liquid_Cooled.json) for details.

## SNMP addon program
SNMP is supported with custom controllers. To allow the custom controller to work with the [SNMP genmon add on program](https://github.com/jgyates/genmon/wiki/1----Software-Overview#gensnmppy-optional), another JSON file must be created in the ~./genmon/data/mib folder. This file must be named the same as the controller file, but the contents is formatted differently. See the file [./genmon/data/mib/Evolution_Liquid_Cooled.json](https://github.com/jgyates/genmon/blob/master/data/mib/Evolution_Liquid_Cooled.json) for details on the format and the [wiki entry on the SNMP addon](https://github.com/jgyates/genmon/wiki/1----Software-Overview#gensnmppy-optional) for details on SNMP OID numbering. 

