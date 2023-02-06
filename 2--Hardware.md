This project has been developed and tested with a Raspberry Pi 3 as the base platform. Since the serial port and network are the only external ports used, the program could be used on other platforms with minor modifications and testing.

In development and testing I used the Raspberry Pi3 with built in WiFi. Depending on your WiFi signal and your generator proximity to the access point your results may vary.

Below is a list of hardware that I used. Since your generator may be different and your network will be different you will need to validate these for your setup.

* Raspberry PI 3 and SD Card. A Class 10 SD card is recommended. Speeds below a class 10 will affect performance in file system reads and writes and you may experience timeouts on the web interface with a slower card.
* Powering your Pi
    * Option 1: [Generator Battery to USB Power Supply](https://smile.amazon.com/gp/product/B01DYE54LI/ref=oh_aui_detailpage_o00_s00?ie=UTF8&psc=1) - Power supply for the Raspberry Pi is attached to battery on the generator. [This adapter](https://smile.amazon.com/HOMREE-Step-Down-Converter-Module-Charger/dp/B07ZQB6S3L/ref=sr_1_5?dchild=1&keywords=12v+to+5v+dc+converter+3a+usbc&qid=1601328672&sr=8-5) or [this one](https://www.amazon.com/Suuwer-Motorcycle-Charger-Charging-Smartphone/dp/B07WXKPTS3) may be more applicable if you are using a Raspberry Pi4 as it has USB-C and 3A output.
    * Option 2 - If you use Ethernet instead of Wifi you can power your pi via PoE with [this](https://www.amazon.com/gp/product/B01MDLUSE7/) adapter, assuming you have a PoE injector or PoE Switch.
    * Option 3 - Power your Pi from the controller connector via the GPIO connector.The wiki page on [making a cable](https://github.com/jgyates/genmon/wiki/3.1--Making-a-Cable) has additional details on the controller pinout.

NOTE: Some people have reported undervoltage errors on the Pi 3 (not the Pi Zero) when powering through the controller connector. While this has not been reported to prevent the application from running it may not be an ideal way to power the Pi. See [this](https://github.com/jgyates/genmon/issues/106) issue for more details.

NOTE: If using the Battery to USB Power Supply to power your pi, you may want to consider replacing the 7.5A fuse that comes with the power supply to a lower value. I have a 2A fuse in mine. This will help protect your pi if surges occur due to a nearby lightening strike.

Regardless of the method you use to power your pi, you must ensure that you your pi and the generator controller are sharing a common ground. If you use a two prong wall adapter to power your pi you will likely see CRC errors unless you connect ground from the controller through your cable insuring your Pi and Controller share a common ground. I opted for USB power connected to the battery.

## Custom HAT
User @skipfire has created a few variants of a raspberry pi HAT (Hardware Attached on Top) that has been specially designed to use with Genmon. You can use one of these and avoid the extra wires needed to connect the pi to the RS-232 board. Using this HAT removes the need for a separate TTL to RS-232 board. There are version for both the normal sized pi and pi zero. You can purchase them [here](https://pintsize.me/store/ols/categories/generator-interface-boards). Some of these HATs offered by @skipfire are designed to work with the HighPi case](https://www.pishop.us/product/highpi-raspberry-pi-case-for-pi4/) and have an extra connector for a fan if your Pi does not have adequate air flow. A 12 inch cable is included with the HAT, and a 1 meter cable upgrade is available.

If you use the custom HAT you should only need the Raspberry pi, SD card and enclosure (with some magnets to mount your enclosure). If you have an Evolution 1.0 or Nexus model you will need either an upgraded cable with battery terminals or an external USB power supply listed below. If you need lengths between 12 inches and 1 meter or longer than 1 meter you can get a few of [these cable extensions](https://www.amazon.com/gp/product/B000M802RG).

## Custom 3D Printed Enclosure
User @evanevery created a 3D printed case to be used with a Pi4 and the [HAT available above](https://pintsize.me/store/ols/categories/generator-interface-boards). You can download the design file for the enclosure [here](https://www.thingiverse.com/thing:4964357)

## Hardware Used
* [This is the enclosure that is used.](https://smile.amazon.com/gp/product/B005UPAN0W/ref=oh_aui_detailpage_o01_s00?ie=UTF8&psc=1)
    This may be to large for some smaller air-cooled generators:
* [Internal Panel for Enclosure](https://smile.amazon.com/gp/product/B005UPE614/ref=od_aui_detailpages01?ie=UTF8&psc=1)
    This may be to large for some smaller air-cooled generators.
* [Adhesive Magnets from Hobby Lobby](http://www.hobbylobby.com/Crafts-Hobbies/Basic-Crafts/Magnets/1%22---8-Pieces-Square-Magnets-with-Foam-Adhesive/p/25089) (used to attach enclosure to generator). I attached the
    enclosure to the inside of my generator housing but your generator may be different.
* [18 or 20 AWG Wire (for cable)](https://smile.amazon.com/gp/product/B00N51OT6C/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)
* [Tubing for cable](https://smile.amazon.com/gp/product/B00542XWXG/ref=oh_aui_detailpage_o04_s00?ie=UTF8&psc=1)  (not recommended, possibly use a smaller diameter tube)
* An alternate method for the cable sleeve is to have an [inner shield for EMI protection](https://www.amazon.com/gp/product/B06VYFGKKY/ref=crt_ewc_title_huc_11?ie=UTF8&psc=1&smid=A38Z015AJ7I755) and an [outer layer for environmental protection](https://www.amazon.com/gp/product/B071WF5K2X/ref=crt_ewc_title_dp_1?ie=UTF8&psc=1&smid=A2N7NRZ9X3BHHN).


    The cable I used connects the Molex connector on the Generator Controller to a DB-9 break-out
    connector. The DB-9 break-out connector is then attached to the RS-232 to TTL converter for the
    Raspberry Pi. Below are the links for the items used in cabling:

* [Molex Crimp tool for cable](https://smile.amazon.com/gp/product/B00OMM4YUY/ref=oh_aui_detailpage_o06_s00?ie=UTF8&psc=1)
* [3.3v TTL to RS232 for RPi](https://smile.amazon.com/gp/product/B00EJ9NAKA/ref=oh_aui_detailpage_o03_s00?ie=UTF8&psc=1) or [this one](https://www.amazon.com/dp/B072KJSS5C/ref=sspa_dk_detail_3?psc=1&pd_rd_i=B072KJSS5C&pd_rd_wg=Nd6FS&pd_rd_r=VZ5RZZSGJ0JP5JMS1AYK&pd_rd_w=UqGO1
), or [this one](https://www.amazon.com/HiLetgo-MAX3232-Converter-Module-Serial/dp/B00LPK0Z9A/ref=asc_df_B00LPK0Z9A/?tag=hyprod-20&linkCode=df0&hvadid=390329205806&hvpos=&hvnetw=g&hvrand=12057979747322657643&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9010585&hvtargid=pla-906418052077&psc=1&tag=&ref=&adgrpid=79862087277&hvpone=&hvptwo=&hvadid=390329205806&hvpos=&hvnetw=g&hvrand=12057979747322657643&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9010585&hvtargid=pla-906418052077). The second one has had some quality issues (two failures reported with new hardware). The critical thing here is that the converter must support RS-232 to 3.3V TTL. If it supports RS-232 to 5V TTL only then it will not work with the Pi. In general the converter would ideally use the MAX3232 or SP3232 chip.

NOTE: [This project](https://github.com/lmamakos/RPi-pHat-Thermocouple) provides an isolated RS-232 interface with external temperature sensors which [genmon supports as an add on](https://github.com/jgyates/genmon/wiki/1----Software-Overview#gentemp-optional).

* Break out DB-9 ([male](https://smile.amazon.com/gp/product/B00WW6YU5G/ref=oh_aui_detailpage_o00_s00?ie=UTF8&psc=1
) or [female](https://smile.amazon.com/gp/product/B01736DOS8/ref=oh_aui_detailpage_o00_s00?ie=UTF8&psc=1), depending on the above level converter you use)

* I used the following Digikey part numbers for the molex connectors for the cable. The Evolution /Nexus controller uses a molex type receptacle:

This is the DigiKey part number of the connector that you will use on your cable (plug). This is required.
   * Receptacle = WM3703-ND - [DigiKey Link](https://www.digikey.com/product-detail/en/molex-llc/39-01-2080/WM3703-ND/61382)
   * Female pin = WM3279CT-ND - [DigiKey Link](https://www.digikey.com/products/en?keywords=WM3279CT)

This is the DigiKey part number of the connector on the controller (receptacle). This is for informational purposes and is not required.
   * Plug = WM3603-ND
   * Male pin = WM2500CT-ND

I used a molex connector on my enclosure and routed the two wires to a break-out box that a DB-9 (see link above) however there are endless ways to make the connection to your enclosure on the Pi.

***NOTE:*** I have since created a new cable using a few of [these](https://www.amazon.com/gp/product/B000M802RG) plugged together. It works great and you do not need to purchase and crimp your own molex plugs. You can just cut one end off and screw it into the DB9 modular adapter. This method is less prone for mistakes in making your cable.

## Creating a Cable

See the [project wiki](https://github.com/jgyates/genmon/wiki/3.1--Making-a-Cable) for info on creating a cable, including alternate methods that do not require using a crimping tool.
