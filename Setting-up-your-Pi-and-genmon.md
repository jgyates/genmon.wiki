The following is an example setup. Please note that there are often several ways to setup things in Linux (gui vs command line, different distributions, etc).  

If you are new to using a Raspberry Pi and Linux please refer to other sources for coming up to speed with the environment. Having a base knowledge will go a long way. This [site](https://www.raspberrypi.org/help/) is a great place to start if you are new to these topic.

If you are not familiar with remote login commands for Linux/Unix, two useful commands if you are not using a GUI on your raspberry pi are "ssh" and "scp". These commands allow you to run your Pi without a monitor or user interface. These program allow you to remotely login to your Pi and remotely transfer files to your Pi. This [page](https://linuxacademy.com/blog/linux/ssh-and-scp-howto-tips-tricks/) describes both programs. You can also do a web search on these programs to find other resources on their use. In short you need to have at minimum a basic understanding of using a command line, preferably some experience with Linux and the ability to transfer files to a Raspberry Pi and execute them.

The Raspberry Pi organization has documentation on installing an operating system on your Raspberry Pi. It is located [here](https://www.raspberrypi.org/documentation/installation/installing-images/README.md).

Assemble the Raspberry Pi 3 and all the physical connections as per the [schematic](https://github.com/jgyates/genmon/blob/master/Diagrams/wiring_schematic.png)

Download [SFD Formatter](https://www.sdcard.org/downloads/formatter_4/) onto your PC or laptop and install this utility for setting up the mini SD Card. Raspberry Pi Operating System installation instructions are located [here.](https://www.raspberrypi.org/documentation/installation/installing-images/)

Insert the SD card into your PC and format the mini SD Card

Once complete, leave the SD card in your PC and go to https://www.raspberrypi.org/downloads/ and select a distribution (NOOBs or Raspbian) to download and extract the files from the zip. Copy all the files from the extracted folder to the SD Card

Eject the SD card from your PC or Laptop and insert into the PI ensuring that you have and HDMI monitor, usb keyboard and mouse connected to your unit. Power up the PI and let the installer setup the Raspberry Pi software. FYI – this takes a while and wait for the system to load. If you are using NOOBs then a GUI will be displayed. If you are using Raspbian Lite then a text based login will be displayed. 

Connect network patch cable to the PI unit and setup your timezone, time and date. Click on terminal window >_ and then type the following:
 
     sudo raspi-config.
     Select Internationalisation Options.
     Select I2 Change Timezone.
     Select your Geographical Area.
     Select your nearest City.
     Select Finish
     Type Reboot at the terminal window.


You need to setup the serial port on the PI 3. Open the terminal window again and type 

     sudo nano /boot/config.txt 

and add the following line at the bottom: 
     
     enable_uart=1 

and then press ctrl-o to save the file, ctrl-x to exit nano.

Leave the terminal window open and confirm the name of the serial port of ttyAMA0 has the alias serial0. Type:

     ls –l /dev/serial*

and confirm that /dev/ttyAMA0 has an alias of /dev/serial0. The output should look like this:

     lrwxrwxrwx 1 root root 7 Apr 12 01:06 /dev/serial0 -> ttyAMA0
     lrwxrwxrwx 1 root root 5 Apr 12 01:06 /dev/serial1 -> ttyS0
 
If serial0 -> ttyS0 instead of serial0 -> ttyAMA0 then you may have attempted to enable the UART via raspi-config. This may cause interference with the console. The onboard serial port is ttyAMA0 and for compatibility reasons you should typically use the alias. In short, to user the onboard serial port with genmon you must user the alias mapped to ttyAMA0, not ttyS0.

Disable the console function of the serial port by typing : 

     sudo systemctl stop serial-getty@ttys0.service
     sudo systemctl disable serial-getty@ttys0.service

Now remove the console from the command line boot file. Type 
     
     sudo nano /boot/cmdline.txt 

and remove the text “console=serial0,115200. Press ctrl o and write the file

At the terminal window now type 

     sudo reboot

To validate your serial port is working properly, use the serialtest.py program in this repository. The software wiki [page](https://github.com/jgyates/genmon/wiki/Software#otherappsserialtestpy-optional) describes the usage of serialtest.py.

Go to https://github.com/jgyates/genmon and click the CLONE or download button. You can also just transfer the files via USB or use the program scp (secure copy). Create a folder called genmon and paste. The other more efficient way is to click the clipboard icon to copy the link and then open a terminal window and type:
 
     sudo git clone https://github.com/jgyates/genmon.git

This will transfer the files to the Pi and in a directory named "genmon". If your Linux distribution does not have the git program installed type "sudo apt-get install git-all" to install git.

Edit the mymail.conf and genmon.conf files as required and copy them into the /etc directory via the terminal window. Open a terminal window and change directory to /pi/genmod and then copy the .conf files to the /etc directory. Type: 

     sudo cp *.conf /etc

If the program 'pip' is not installed on your system, type:
     
     sudo apt-get update
     sudo apt-get install python-pip

To install crcmod type:
     
     sudo pip install crcmod

Once completed type the following to type:  

     python -m crcmod.test

Now install the pyserial application via the terminal window: type:

     sudo apt-get install python-serial

This python module may already be installed on your system.


When completed type:

     sudo pip install Flask

Now test the serial connection with minicom to make sure it works. Loopback tx to rx in your cable. what you type in minicom will appear on the minicom screen if you serial communication and cable are working.
 
Next, open a terminal window and test genmon.py : 

     sudo python genmon.py


You can change the genmon.conf file : displayoutput = true and then change displaystatus = true and displaymonitor = true to be able to validate the data coming from the genset Modbus for testing. After you have validated your setup you can return to the default setting of displayoutput = false as you can use the program ClientInterface.py to display the same information from a remote system or use the web interface supplied by Flask and genserv.py., or just use the email interface alone.

To run the genmon.py in the background and leave it running: 

     sudo python genmon.py &

To stop the program from running in the background 

     sudo pkill –f genmon.py

To use the client to interface with the application. Make sure that ClientInterface.py, myclient.py and mylog.py are located in the same directory that you are executing ClientInterface.py. If running ClientInterface.py on the raspberry pi type: 

     python Clientinterface.py localhost 

or if on a remote system type:

     python Clientinterface.py <ip address of the raspberry pi> 

(don’t use DHCP – assign static IP address if using this method)

Now a script needs to be made that allows all these applications to run together

Open a terminal window to the genmon directory. In the example script below, genmon.py is required, genserv.py and gengpio.py are optional based on your needs. In the genmon directory type: "nano startmon.sh"
Cut and paste this into the script or re-type it:
     
     #!/bin/bash
     sudo python /home/pi/genmon/genmon.py &
     sleep 10
     sudo python /home/pi/genmon/HTTP/genserv.py &
     Sudo python /home/pi/genmon/OtherApps/genpio.py &

or if you have arranged all the *py files into a different directory, then you can reference that directory above in the script. To use the above script, a copy of myclient.py and mylog.py must be in both the HTTP directory and the OtherApps directory. Alternatively you can put everything on one directory and modify the script accordingly.

Press Control-X and return to save

Now make the script execute-able : 

     chmod 775 startmon.sh

Now test by typing 

     sh startmon.sh 

The script should run and then test with clientinterface.py

Install Crontab via the GUI if you have a GUI on your Pi: 

     sudo-apt get install gnome-schedule

to install the task scheduler GUI. This will install a gui based scheduler on your raspberry start programs. Open this application to add the startmon.sh to run every time the unit reboots. You can also skip this step and use the crontab without the gui via command line. 

Or from a terminal window:

First create a logs directory in home/pi called logs. Navigate to home/pi and mkdir logs, now type: 

     sudo crontab –e 

Note, that "crontab -e" will just open a console based text editor that you can edit the crontab script. The first time you run "crontab -e" you will be prompted to chose the editor. I recommend nano. From the contab window, add the following to the bottom of the crontab script

     @reboot sh /home/pi/genmon/startmon.sh >/home/pi/logs/cronlog 2>&1

And save the crontab schedule. (if using nano type press ctrl-o to save the file, ctrl-x to exit nano)
