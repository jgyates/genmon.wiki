Work in progress...

# Introduction
This project will monitor a backup generator that utilizes the Generac Evolution Controller. The project is written mostly in python and has been tested with a Raspberry Pi 3. Ideally you would need to create a physical enclosure for your raspberry pi and possibly make a cable to connect the raspberry pi to the Evolution controller. If you are comfortable doing these things and you have a backup generator that has an Generac Evolution controller then this project may be of interest to you.

## Functionality
   The software supports the following features:

    Monitoring of the generator to to detect and report the following:
        - Maintenance, Start / Stop and Alarm Logs
        - Generator warnings and faults (Wiring Error, High Temp on air cooled models, Low Oil Pressure,
                low coolant on liquid cooled models)
        - Generator Status:
            - Engine State
                - Generator Switch State (Auto, On, Off)
                - Generator Engine State (Stopped, Starting, Exercising, Running Manual,
                    Running Utility Loss, Stopped due to Alarm, Cooling Down)
                - Battery Voltage and Charging Status
                - Relay Output State: (Starter, Fuel Relay, Battery Charger, others for liquid cooled models)
                - Engine RPM, Hz and Voltage Output
                - Generator Controller Time
            - Line State
                - Utility Voltage Level
                - Transfer Switch State
        - Outage Information
            - Time since last outage
            - Current Utility Voltage
            - Min and Max Utility Voltage since program started
        - Maintenance Information
            - Weekly Exercise time, day and duration
            - Hours till next scheduled service
            - Total Run Hours
            - Firmware and Hardware versions
        - Various statics from the generator monitor including time since program launched,
              MODBUS / serial communications health and program health.
    Email notification of :
        - Engine state change
        - Switch state change
        - Critical or Warning messages from the generator
    Web based application for viewing status of the generator
    Command Line application (all the functionality of email plus set generator time)
    Ability to set exercise time and set generator time (email and command line only)

## Testing
    This software was written by one person with access to one generator. The model used
    for testing and development is a liquid cooled model. The software was written with
    every intention of working on liquid and air-cooled models with the Evolution
    controller however the author has not tested all scenarios.

## Known Issues:
    Some code exist for remotely starting the generator and remotely activating the
    transfer switch, however this is highly experimental. Additional work is needed before
    this functionality is fully enabled.

    The ability to determine the hours the generator has run is enabled in the code, 
    however the ability to read the backup vs exercise time (backup + exercise = total 
    run hours) is not implimented.

    The Controller contains a register that should hold details about the model of the
    generator. My controller was replaced and as a result, the register on my system has
    not been properly initialized. I would need feedback from other people to determine
    the format of this register.

## Connectivity
    This application was written to be agnostic of the underlying network media (i.e. WiFi,
    Ethernet, etc). Testing and development was performed with WiFi. WiFi access points
    were connected to an uninterruptible power supply (UPS) so connectivity is not lost
    power is transferred from the utility to the generator.


# [Software](https://github.com/jgyates/genmon/wiki/Software)

# [Hardware](https://github.com/jgyates/genmon/wiki/Hardware)

# [Design](https://github.com/jgyates/genmon/wiki/Design)

# [Modbus Registers](https://github.com/jgyates/genmon/wiki/Modbus-Registers)