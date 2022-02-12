# Genmon Supporting Other Controller Types

Begining with genmon V1.17.0, to support other types of generator controllers the software supports an extensible architecture that will allow for additional controllers to be defined in a JSON format file based on modbus registers and numeric and bit definitions within the modbus registers. If new controllers are defined feel free to submit them to the project. New JSON files can be added to genmon/data/controllers and the advanced page will display them as a configuration option.

## How to Create Support for Additional Controllers

### Know the modbus addresses
Use the [modbusdump.py](https://github.com/jgyates/genmon/blob/master/OtherApps/modbusdump.py) program in the OtherApps folder to validate either serial or serial over TCP communications with the controller. If you do not know the modbus address the controller uses you can potentially use this program to help determine the modbus address used. The genmon software will need to know the modbus address.

### Obtain the modbus register definitions for your controller.
Using this information you can create a JSON format file that can be added to the project that will allow the generator to be supported with genmon. Note that complex manipulation of modbus register data is not supported wit this method so displaying log files or operations that deal with time and date are not supported using the JSON method at this time. The JSON file format syntax is listed below.

## Enable the Custom Controller Type

***Enable the Custom Controller Type*** - To enable the support for a user defined controller, modify the following entry to your /etc/genmon.conf file or change this value from the advanced page in the web interface.

    controllertype = custom
    import_config_file = filename.json

where filename.json is a JSON formatted file (see below) in the genmon/data directory. **Note**: These values can be set from the advanced settings page. Double click the gear icon in the web interface to access the advanced settings page.

## JSON File Syntax

The file format is standard JSON format. The file can be validated using an online JSON format checker like [this one](https://jsonlint.com/). If the format does not conform to the JSON standard genmon will not load properly.

The file contains a single JSON object. Within the objects are several other objects. Presently there are no nested objects past the first level objects supported. The high level objects supported are:

"controller_name" - The name displayed for the controller in the software
“rated_max_output_power_kw" - Integer value. For example a 22kW system would use 22 for this value
“rated_nominal_voltage" - Integer value. This is typically 240 for US singled phase. For three phase put the maximum voltage of the combined phase. This value is used to set the gauge markings.
"rated_nominal_rpm” - Integer value, typically 1500, 1800, 3000 or 3600
"rated_nominal_freq" - Integer value. Typically 60 or 50
"nominal_battery_voltage" - Integer value. Typically 12 or 24
"generator_phase" - The phase of the generator (i.e. 1 or 3). This is an integer value
"base_registers"  - an object of registers (4 digit hex values) and the length of each register. Each register must be multiples of 2.

The following JSON objects define logic conditions that can be performed on the resulting modbus data. All of the following objects consist of a single list of one or more condition objects. Some lists are evaluated as a single logic operation with multiple conditions (e.g. switch_state) and others are a list of multiple logic operations (e.g. status). A condition object is defined as a JSON object with the following members:

  * "reg" - modbus register. This value must be included in base_registers and it's length is also defined there. This value is a 4 digit string formatted as a hex number (e.g. "01fe")
  * "title" - A Title for the object. For single logic operations the name of the object is the same. For multiple operations the name is unique for each object in the list.
  * "type" - The describes the type of interpretation on the modbus data. Valid entries for this field are:
     * "bits" - The modbus value is AND-ed with the mask. If the result is equal to the "value" field, the the "text" field is displayed.
     * "int" - Integer value. The modbus value is AND-ed with the mask and the resulting integer value is returned.
     * "float" - Float value. The "multiplier" value is multiplied by the modbus value and a floating point value is returned.
     * "regex" - If the regex type is specified a "regex" field is used. The "regex" field contains a regular expression string (e.g. "^(1[0-9a-f]|[1-9a-f])$") to compare against the modbus results. The modbus results are stored in a hex string (e.g. "00a4"). If the regular expression evaluation is a match the "text" field is returned.
     * "default" - For single logic operations, if not condition is evaluated as true, this type of condition's "text" field will be used.
  * "mask" - This is a string representing a hex number. A logical AND operation is performed between the mask value value and the value read from the modbus register. The result of this is used to get the end value of the modbus register. This "mask" allows bits that are zero to be ignored in further calculations.
  * "value" - Used for type "bits", see above
  * "text" - The text string returned if type "bits" or type "regex" result in a True state
  * "sensor" - Used for gauge and sensor objects. Defines the type of sensor. Valid sensor types are: batteryvolts,linevolts,current,power,frequency,rpm,fuel,level,position,temperature,pressure,powergraph. These values determine the type of gauge or graph displayed. Only one powergraph is supported.
  * "nominal" - Used for gauge and sensor objects. Defines the nominal value of a gauge.

The following are the types of single condition lists (i.e. only one item in each list of objects is evaluated as true):

* "switch_state" - Defines the conditions of the switch state.
* "alarm_active" - Defines if an alarm is active. This is just an indicator if an alarm is active, not a specific alarm type.

The following are the types of multiple condition lists (i.e. all true entries are included in the returned status):
* "status" - This list of objects determines the data displayed on the Status page of the web interface.
* "maintenance" - This list of objects determines the data displayed on the Maintenance page of the web interface.
* "alarm_conditions" - Defines the different types of alarms.
* "generator_status" - Defines the generator status. This object is optional. For some controllers only switch_state and engine_state are needed.
* "engine_state" - Defines the state of the engine.

Other types of objects:
* "gauges" This list of objects defines the gauges displayed and the modbus values displayed.
* "power" - Optional. This is defines the power output in kW.
* "fuel" - Optional. This defines the fuel level as a percentage.
* "run_hours" - This defines the run hours as an integer or float.
* "buttons"  Optional. This list of objects defines the buttons displayed on the maintenance page and the modbus write commands that are issued if the button is pressed.

### gauges

    ```javascript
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
      '''

## Currently Supported via the Custom Controller Interface:

| Controller | JSON File | Description |
|---|---|---|
| Evolution Liquid Cooled  | evo_lc.json | Generac Evolution Liquid Cooled (Diesel)|
| Deep See Electronics Genset Controller | Deepsea_controller.json | https://www.deepseaelectronics.com/genset |
