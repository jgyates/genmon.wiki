
# Tip and Tricks

## Extending the life of your SD card

Using a raspberry pi as an always connected monitoring device can be tough on your SD card as the linux kernel and installed apps are continuously updating the system logs. One way to prolong your SD card is to use the application log2ram. This program will create a RAM based disk for the /var/log/ directory. This RAM disk is periodically flushed to your SD card. This reduces the number of writes to the SD card which extends the life of the Flash memory on the card.

[This page](https://ostechnix.com/how-to-write-log-files-in-ram-using-log2ram-in-linux/) describes how to install log2ram.



