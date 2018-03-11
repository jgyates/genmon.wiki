This page describes the way to setup genmon without using the supplied setup script. If you want to use the script refer to this [page](https://github.com/jgyates/genmon/wiki/Setting-up-your-Pi-and-genmon).

The first step is to setup your Raspberry Pi to enable the serial port. This is covered in this [wiki page](https://github.com/jgyates/genmon/wiki/Setting-Up-Your-Pi-and-Serial-Port)

The next step is to download the genmon project files to your Raspberry Pi. The easiest way to do this is to use the "git" program. Most Raspberry Pi distributions include the git program (except Debian Lite). If your distribution does not include git then type:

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

To restart genmon and genserv type:

     ./startgenmon.sh restart


Now test by typing 

     ./startgenmon.sh start 

In another terminal windows you can run ClientInterface.py to test genmon.

     python ClientInterface.py localhost

To make genmon run on boot type

     sudo crontab –e 

Note, that "crontab -e" will just open a console based text editor that you can edit the crontab script. The first time you run "crontab -e" you will be prompted to chose the editor. I recommend nano. From the contab window, add the following to the bottom of the crontab script

     @reboot /home/pi/genmon/startgenmon.sh start

And save the crontab schedule. (if using nano type press ctrl-o to save the file, ctrl-x to exit nano). Now, every time your system is booted genmon will start.

**NOTE**: If you see any timeout errors in the log file when starting or if you experience issues where there are failures when starting on reboot but a manual start works, try adding a delay of 30 seconds to the start of the script after boot, like this:

     @reboot sleep 30 && /home/pi/genmon/startgenmon.sh start
