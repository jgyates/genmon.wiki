
You have a couple of optionsif you want to update a previously installed copy of genmon to the lastest version. Both assume a PC is connected to the same network as your pi. Both of these examples assume an IP address of IPADDRESS (replace this with the actual IP address of your pi)

You will need the ssh tool for the first option and the tool scp for the second. If you use Windows, you can install PuTTY as it contains a graphical ssh / scp tool. These tools (ssh and scp) are included in linux and macOS.

[Putty Download link](http://ged.msu.edu/angus/tutorials/using-putty-on-windows.htm)

 ## Method 1

Use a secure shell (ssh) to make a terminal connection on your PC into your pim then refresh your git repository.
Open a command prompt on a linux or macOS system and type (use PuTTY for Windows):

    ssh pi@IPADDRESS

you will be prompted for the username of the pi user on your pi. Then change directories into your genmon directory and update the git repository by typing:

    git pull

This will update to the latest, or, if you have modified any files and want to overwrite them then type:

    git fetch origin
    git reset --hard origin/master

This command will update your entire repository to the latest. It will not overwrite your /etc/genmon.conf file. You will need to change the If you want to use any new options you will need to update your file manually. If you do a "git reset" you will need to type "sudo chmod 755 ./startgenmon.sh" to change the permissions again like you did during install. Once your files are updated you can restart genmon via the ./startgenmon.sh scripts, or just reboot your system (sudo reboot now)

The script file named "genmonmaint.sh" in the repository will perform the "git reset --hard origin/master" command. To update to the latest version of genmon with this script type:

    bash ./genmonmaint.sh update

## Method 2

The second option is to download the files from the github site and copy them from your PC with the secure copy command (scp). From a terminal / command windows on Linux or macOS (or use PuTTY for Windows) copy the files over with the terminal command:

    scp fileToCopy pi@IPADDRESS:./genmon

In the above directory ./ is the home directory of the pi user on your system with and IP address of IPADDRESS and the file will be copied into the genmon directory.

In my opinion the first option is the easiest, but it is good to know the second one as it comes in handy sometimes.


## Errors that Can Occur When Updating

Once the update is complete and you restart genmon, if you see any errors when loading the program it may be caused by needing to install an python library. The following commands add python libraries that were added in subsequent revisions of genmon.

     sudo pip install pytz

And

     sudo pip install configparser


These two modules (pytz and configparser) were added with new features around November 2017 (version 1.4).

You will need to refresh your browser to view the updated web pages. Some users have reported need to clear their browsing history, however I have not seen this to be the case in my experience.
