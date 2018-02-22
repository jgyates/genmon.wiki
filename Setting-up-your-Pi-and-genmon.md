The following is an example setup. Please note that there are often several ways to setup things in Linux (gui vs command line, different distributions, etc).  

If you are new to using a Raspberry Pi and Linux please refer to other sources for coming up to speed with the environment. Having a base knowledge will go a long way. This [site](https://www.raspberrypi.org/help/) is a great place to start if you are new to these topic.

If you are not familiar with remote login commands for Linux/Unix, two useful commands if you are not using a GUI on your raspberry pi are "ssh" and "scp". These commands allow you to run your Pi without a monitor or user interface. These program allow you to remotely login to your Pi and remotely transfer files to your Pi. This [page](https://linuxacademy.com/blog/linux/ssh-and-scp-howto-tips-tricks/) describes both programs. You can also do a web search on these programs to find other resources on their use. In short you need to have at minimum a basic understanding of using a command line, preferably some experience with Linux and the ability to transfer files to a Raspberry Pi and execute them.

The Raspberry Pi organization has documentation on installing an operating system on your Raspberry Pi. It is located [here](https://www.raspberrypi.org/documentation/installation/installing-images/README.md).

Assemble the Raspberry Pi and all the physical connections as per the [schematic](https://github.com/jgyates/genmon/blob/master/Diagrams/wiring_schematic.png)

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

In some cases you may need to disable Bluetooth also, depending on your firmware revision in your Pi. To disable Bluetooth add the following to the bottom of /boot/config.txt:

    dtoverlay=pi3-disable-bt

and then press ctrl-o to save the /boot/config.txt file, ctrl-x to exit nano.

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

The next step is to download the genmon project files to your Raspberry Pi. The easiest way to do this is to use the "git" program. Most Raspberry Pi distributions include the git program (except Debian Lite). If your distrubtion does not include git then type:

     sudo apt-get install git

Once git is installed on your system, make sure you are in the /home/pi directory, then type:

     git clone https://github.com/jgyates/genmon.git

The above command will make a directory in /home/pi named genmon and put the project files in this directory.

To validate your serial port is working properly, use the serialtest.py program in this repository (in OtherApps directory). The software wiki [page](https://github.com/jgyates/genmon/wiki/Software#otherappsserialtestpy-optional) describes the usage of serialtest.py.

Next, edit the mymail.conf and genmon.conf files as required and copy them into the /etc directory via the terminal window. Open a terminal window and change directory to home/pi/genmon and then copy the .conf files to the /etc directory. Type: 

     sudo cp *.conf /etc

If the program 'pip' is not installed on your system, type:
     
     sudo apt-get update
     sudo apt-get install python-pip

To install crcmod type:
     
     sudo pip install crcmod

Once completed type the following to test:  

     python -m crcmod.test

Next install the timezone library (pytz):

     sudo pip install pytz

Next install configparser. To install type the following command:

     sudo pip install configparser

Note: Python 2.7 includes the ConfigParser (mixed case) library, however for better python 3.x compatibility this project uses the configparser (lower case) library.

Now install the pyserial application via the terminal window: type:

     sudo apt-get install python-serial

This python module may already be installed on your system.


When completed type (Flask is if you are using the web interface supplied by genserv.py):

     sudo pip install Flask

Please note that Flask version 0.12 or higher is recommended. You can validate your version of Flask by the following command:

     pip freeze | grep Flask

The output should show Flask==0.12.0 or higher. If your version of flask is not at least 0.12.0 then update your Flask with the following command:

     sudo pip install Flask -U
 
Now test the serial connection with testserial.py to make sure it works. For the test make sure to loopback tx to rx in your cable.
 
Next, test genmon by typing : 

     sudo python genmon.py

You can change the genmon.conf file : displayoutput = true and then change displaystatus = true and displaymonitor = true to be able to validate the data coming from the genset Modbus for testing. After you have validated your setup you can return to the default setting of displayoutput = false as you can use the program ClientInterface.py to display the same information from a remote system or use the web interface supplied by Flask and genserv.py., or just use the email interface alone.

To run the genmon.py in the background and leave it running: 

     sudo python genmon.py &

To stop the program from running in the background 

     sudo pkill –f genmon.py

To use the client to interface with the application. Make sure that ClientInterface.py, myclient.py and mylog.py are located in the same directory that you are executing ClientInterface.py. If running ClientInterface.py on the raspberry pi type: 

     python ClientInterface.py localhost 

or if on a remote system type:

     python ClientInterface.py <ip address of the raspberry pi> 

(don’t use DHCP – assign static IP address if using this method)


Open a terminal window to the genmon directory. The project file startgenmon.sh is a script that will start and stop genmon and genserv. First we need to make the script executable:

     sudo chmod 775 startgenmon.sh

To start genmon and genserv type:

     ./startgenmon.sh start

To stop genmon and genserv type:

     ./startgenmon.sh stop

Note: the startgenmon.sh script assumes that the project files are located in /home/pi/genmon.

Now test by typing 

     ./startgenmon.sh start 

In another terminal windows you can run ClientInterface.py to test genmon.

     python ClientInterface.py localhost

To make genmon run on boot type

     sudo crontab –e 

Note, that "crontab -e" will just open a console based text editor that you can edit the crontab script. The first time you run "crontab -e" you will be prompted to chose the editor. I recommend nano. From the contab window, add the following to the bottom of the crontab script

     @reboot sh /home/pi/genmon/startgenmon.sh start

And save the crontab schedule. (if using nano type press ctrl-o to save the file, ctrl-x to exit nano). Now, every time your system is booted genmon will start.

**NOTE**: If you see any timeout errors in the log file when starting or if you experience issues where there are failures when starting on reboot but a manual start works, try adding a delay of 30 seconds to the start of the script after boot, like this:

     @reboot sleep 30 && sh /home/pi/genmon/startgenmon.sh start
