# Kohler (Rehlko) RDC2 Controller

***Beta:*** support for the RDC2 is new and is being tested in [discussion #1161](https://github.com/jgyates/genmon/discussions/1161). If you have an RDC2, please read the beta notes there and consider sending captures.

genmon can read the Kohler (now Rehlko) RDC2 controller used on Kohler residential standby generators. The work is based on the protocol research by andrewroydshayes ([rdc-protocol-research](https://github.com/andrewroydshayes/rdc-protocol-research), [rdc-proxy](https://github.com/andrewroydshayes/rdc-proxy)).

## How it works

The RDC2 does not use Modbus and does not answer requests. It connects to the Kohler cloud over its Ethernet port (`devices.kohler.com`, or `devices.rehlko.com` on newer firmware, TCP port 5253) and sends its values there every second. genmon sits on that connection:

- genmon receives the controller's connection, reads the values and passes the connection on to the Kohler cloud, so the Kohler app keeps working.
- When the internet is down, genmon can stand in for the Kohler cloud, so you still see the generator during an outage.
- genmon only reads. It never sends anything to the controller that the Kohler cloud did not send. Changes made in the Kohler app (for example the exercise settings) pass through genmon to the controller as before.

genmon needs to run on Linux (for example a Raspberry Pi) on the same network as the controller. No cable to the generator is needed: the controller's Ethernet cable is all.

## Supported Features

- **Status:** engine state, battery voltage, oil and controller temperature, generator and utility voltage and frequency, load shed relays, generator time
- **Maintenance:** model, serial number, exercise settings and next exercise, last and next maintenance, operation hours
- **Outage detection:** from the utility voltage. The controller does not send its threshold and pickup voltages: genmon uses 60% and 80% of the nominal line voltage (144 V and 192 V for 240 V)
- **Home Assistant:** the values above, through genhalink and the genmon Home Assistant integration

Not available yet:

- Alarms and fault codes
- The Off / Auto / Run switch position
- Total run hours
- Remote start and stop, setting the exercise time and setting the generator time from genmon
- The generator's kW rating and fuel type (set them on the Settings page, see below)

## Settings

On the Settings page, under General, set Maximum kW Output and Fuel Type to your generator's: the controller does not send them (Maximum kW Output is used for the Rated kW shown on the Maintenance page and in Home Assistant).

On the Settings page, under Advanced:

| Setting | Use |
| --- | --- |
| Controller Type | `kohler_rdc` |
| Kohler Cloud Connection | `auto` (default): pass the connection on to the Kohler cloud while the internet works, and stand in for the cloud when it is down. `proxy`: always pass it on. `local`: always stand in for the cloud (the Kohler app gets no updates). genmon must have passed one connection on to the cloud before it can stand in for it (see "The handshake file" below) |
| Kohler RDC Port | The port genmon listens on for the controller, 5253. Change it only if you use a port forward to a different port |
| Kohler Cloud DNS Server | The DNS server genmon asks for the Kohler cloud's address (default 8.8.8.8). It must not be a server that has the DNS override described below. If its answer is still genmon itself (see "Routers that answer all DNS queries" below), genmon asks Google or Cloudflare over HTTPS instead. With the network script, genmon connects to the address the controller was connecting to, and uses this server only to check that the cloud can be reached |
| Kohler Cloud Address | Optional: the Kohler cloud's IP address, used instead of a DNS look up. Normally left blank: Kohler can move the cloud to another address, so use it only as a test |
| Record Kohler RDC Captures | Saves what the controller and the cloud send to files, to help add support for more values. See "Captures" below |

If the computer running genmon has a firewall, allow incoming TCP port 5253.

## Sending the Controller's Connection to genmon

The controller connects to the Kohler cloud, so its connection must be sent to genmon instead. There are three ways to do this. Use one of them.

### A. DNS override

In your router, Pi-hole or AdGuard, add local DNS entries that point both `devices.kohler.com` and `devices.rehlko.com` at the IP address of the computer running genmon. The controller must get its DNS from that server (it normally does, through DHCP). genmon looks up the real cloud address through the Kohler Cloud DNS Server setting, which must be a different server.

If your DNS server sets DNS per device (for example by MAC address), check your router's DHCP list for every address that belongs to the generator. The controller can use a different MAC address than the one its screen shows, and a second address can appear (seen with Kohler's wireless extension kit). Give each of them the DNS entries. After a DNS change the controller keeps its open connection to the cloud: power cycle it (or the wireless kit unit at the generator) so it connects again. (Thanks @arw00d)

**Routers that answer all DNS queries.** Some routers answer every DNS query on the network themselves, even the ones sent to another server such as 8.8.8.8. UniFi gateways do this with ad blocking turned on. genmon then gets its own address back for the cloud, so it cannot pass the controller's connection on, and the Kohler app shows "Not receiving Data". genmon detects this, writes it to `kohler_rdc.log`, and looks the cloud up over HTTPS instead (DNS over HTTPS to Google at 8.8.8.8 or Cloudflare at 1.1.1.1, port 443). If those are blocked too, turn the feature off for the computer running genmon, or set Kohler Cloud Address as a test. To check what genmon gets, run `nslookup devices.kohler.com 8.8.8.8` on that computer (install it with `sudo apt install dnsutils`): it should give public addresses, not the computer's own. (Thanks @Mehrdadg)

### B. Port forward (DNAT) on the router

Forward TCP port 5253 *from the controller's IP address only* to the IP address of the computer running genmon, same port. Limit the rule to the controller's address. Otherwise genmon's own connection to the Kohler cloud is sent back to genmon.

### C. The Pi in the controller's cable (network script)

If you cannot change your router's DNS or port forwards, the Pi can sit in the cable between the controller and the network. This needs a second Ethernet port on the Pi, for example a USB Ethernet adapter, and NetworkManager and nftables on the Pi (Raspberry Pi OS Bookworm or later has NetworkManager; install nftables with `sudo apt install nftables`).

The script `OtherApps/kohler_rdc_network.sh` sets this up in one of two modes:

- **Bridge mode (`-b`):** the Pi joins its network port and the second port. The controller stays on your home network and gets its address from your router as before. Needs the Pi on Ethernet: Wi-Fi can not be bridged.
- **Routed mode (`-r`):** the second port is a small network of its own. The Pi gives the controller an address and passes its traffic on to your network (NAT). The Pi's own connection can be Ethernet or Wi-Fi, so this works with a Pi on Wi-Fi and one USB Ethernet adapter. The controller must be set to get its address by DHCP.

In both modes the controller's connections to port 5253 go to genmon, which learns the cloud address the controller was connecting to, so no DNS entries are needed. All other traffic passes through unchanged. The setup stays after a restart (the systemd unit `genmon-kohler-rdc.service` applies it at each start).

To set up:

1. Connect the second port of the Pi to the controller, and the Pi's network port (or Wi-Fi) to your network.
2. Run one of these (replace the path if genmon is not in `~/genmon`):

   ```
   sudo bash ~/genmon/OtherApps/kohler_rdc_network.sh -b -t 10     # bridge mode
   sudo bash ~/genmon/OtherApps/kohler_rdc_network.sh -r -t 10     # routed mode
   ```

   In bridge mode your connection to the Pi (for example SSH) drops for a moment while the network port moves into the bridge. `-t 10` undoes the setup after 10 minutes unless you keep it, so a mistake can not leave the Pi off the network.
3. Check that the Pi is still on the network, then keep the setup:

   ```
   sudo bash ~/genmon/OtherApps/kohler_rdc_network.sh -k
   ```

Other options:

| Option | Use |
| --- | --- |
| `-s` | Show the setup and its state |
| `-x` | Remove the setup: the network is back as before |
| `-i <device>` | The port the controller is connected to, if there is more than one other Ethernet port (default: the Ethernet port that is not the network port) |
| `-u <device>` | The Pi's network port (default: the port of the default route) |
| `-p <port>` | genmon's port, if Kohler RDC Port is not 5253 |
| `-h` | Help |

The systemd unit runs the script from where it was when you set it up, so leave genmon in the same folder, or run `-x` and set it up again after moving it.

***Note:*** with the Pi in the controller's cable, the controller can not reach the Kohler cloud while the Pi is off or restarting.

## Checking the Connection

The controller keeps its current connection to the cloud, so it only comes to genmon when it next connects. To make that happen at once, unplug the controller's Ethernet cable for a minute.

On the Monitor page, Communication Stats should then show:

- **Connection Mode:** `proxy` (passing the connection on) or `local` (standing in for the cloud)
- **Controller Address:** the controller's IP address
- **Kohler Cloud** and **Kohler Cloud Name:** the cloud address and name the controller uses
- **Messages:** going up every second

The log for the RDC2 is `kohler_rdc.log` in the genmon log folder (normally `/var/log/genmon/`).

## The Handshake File

When a connection is passed on to the Kohler cloud for the first time, genmon saves the start of the session to `kohler_rdc_handshake.json` in the genmon config folder (normally `/etc/genmon`). genmon needs it to stand in for the cloud. It holds your controller's keys for the Kohler cloud: genmon keeps it readable only by itself. ***Do not post or share this file.***

## Captures

With Record Kohler RDC Captures on, genmon writes the messages between the controller and the cloud to files in the `kohler_rdc_captures` folder in the genmon log folder. A new file starts for each connection and every 5 MB, and the 40 newest files are kept. genmon replaces the serial number, the account and controller IDs and the device keys with made up values. genmon finds the device keys by their place in the connection's opening messages (the handshake). If a controller's handshake is laid out differently, genmon leaves it out of the capture (the file shows `"Handshake": null`) and records the rest.

Please don't post captures in the GitHub discussions. Email them to generatormonitor.software@gmail.com instead (zip them if they are large), so they stay off the public forum. Anything used for the genmon tests is checked so that no private data goes into the repository.

## Going Back

Set Controller Type back to what it was, and remove the DNS entries or the port forward, or run the network script with `-x`. The controller then connects straight to the Kohler cloud again.
