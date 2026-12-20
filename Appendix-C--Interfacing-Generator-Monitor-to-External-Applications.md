GenMon supports multiple ways to export information to external applications. Applications can interface via TCP/IP. The ClientInterface.py python module is a wrapper for TCP/IP communications to GenMon. In addition the web server application [genserv.py](https://github.com/jgyates/genmon/wiki/1----Software-Overview#genservpy-web-applicationoptional) is an additional layer that uses [ClientInterface](https://github.com/jgyates/genmon/wiki/1----Software-Overview#clientinterfacepy) module internally to expose a web based interface. Both the ClientInterface and the web interface support exporting data in ASCII and [JSON](https://en.wikipedia.org/wiki/JSON) format. The ClientInterface supports many [commands](https://github.com/jgyates/genmon/wiki/1----Software-Overview#genmonpy-required) to export data which are documented in the Genmon documentation. In addition JSON specific commands have been added. These JSON commands mimic existing GenMon commands in the type of data that is exported, however the format of the data is JSON instead of ASCII. The JSON commands are:


* status_json - export generator status
* status_num_json - export generator status in numeric format
* outage_json - export outage information
* maint_json - export maintenance information
* monitor_json - export information about genmon
* logs_json - export generator logs
* registers_json - export primary registers of the generator controller
* allregs_json - export primary registers and raw log registers


The following repository items are examples of how to interface to Genmon:

* Web UI - [genserv.py](https://github.com/jgyates/genmon/blob/master/genserv.py), [/static/js/genmon.js](https://github.com/jgyates/genmon/blob/master/static/js/genmon.js). These modules show how to interface to genmon via the web interface.
* [ClientInterface.py](https://github.com/jgyates/genmon/blob/master/ClientInterface.py) - This command line application uses the myclient.py python module to make socket calls. See the genmon documentation for use.
* [ClientInterface.java](https://github.com/jgyates/genmon/blob/master/OtherApps/ClientInterface.java) - This java module is the java equivalent of myclient.py. It has had minimal testing but is provided as an example of interfacing to genmon via java
If there are any questions regarding how to interface to genmon, feel free to open a thread in the issues section of this project.

## Displaying External Information in the Web UI
The Generator Monitor can display end user data on the Monitor page in the Web Interface. Data is imported into the Generator Monitor by storing JSON formatted data in a file named "userdefined.json" in the genmon directory. The directory can be changed via the advanced settings. For example you could create a python program that will read the pi's GPIO pins every 5 seconds. If the GPIO changed the program could re-write the userdefined.json file to show the GPIO status.

The format of the JSON file can be any valid JSON however for optimal visibility it is best to format the data in this way:

```json
    [
        {
            "EmonPi": [
                {
                    "Total Power": "12614"
                },
                {
                    "Power L1": "6854"
                },
                {
                    "Power L2": "5760"
                },
                {
                    "VRMS": "121.39"
                },
                {
                    "Pulse Count": "66067"
                }
            ]
        },
        {
            "Power": [
                {
                    "Time": "Saturday March 28, 2026 20:42:44"
                },
                {
                    "Value": "12614"
                },
                {
                    "High": "21336"
                },
                {
                    "Low": "2138"
                }
            ]
        },
        {
            "Temperature Node": [
                {
                    "Time": "Saturday March 28, 2026 20:42:00"
                },
                {
                    "Temperature": "64.4"
                },
                {
                    "Battery": "2.8"
                },
                {
                    "Rssi": "-73"
                },
                {
                    "Pulsecount": "1"
                },
                {
                    "External Temperature": "5.0"
                },
                {
                    "Humidity": "41.5"
                }
            ]
        }
    ]
```

Note that in the above example, a new section (EmonPi) is denoted by an object with a list 

## Home Automation
There are a few folks who have integrated Genmon with some home automation software like Grafana, NodeLink and Home Assistant. For more info search the issues in this project for the "automation" label. To better integrate with home automation software, the program [genmqtt.py](https://github.com/jgyates/genmon/wiki/1----Software-Overview#genmqttpy-optional) was created to import genmon data into a MQTT broker. MQTT is a transport protocol that is used in "Internet of Things" (IoT) and Home Automation applications.

### Home Assistant
There are two ways to integrate genmon with Home Assistant without writing YAML:

* The [genhalink](https://github.com/jgyates/genmon/wiki/1----Software-Overview#genhalinkpy-optional) add on with the [genmon Home Assistant integration](https://github.com/jgyates/genmon-ha) (no MQTT broker needed).
* The [genhomeassistant](https://github.com/jgyates/genmon/wiki/1----Software-Overview#genhomeassistantpy-optional) add on written by @jtubb, which uses MQTT discovery.

## Web API

The web interface (genserv.py) answers commands at `/cmd/<command>`. For example, if your Pi is at IP address 192.168.1.10 and uses the default web port (8000), this URL returns the status as JSON:

        http://192.168.1.10:8000/cmd/status_json

From the Linux command line you can use curl:

         curl http://192.168.1.10:8000/cmd/status_json

You can get all the info that is displayed in the web app with these commands:

         status_json, maint_json, outage_json, logs_json, monitor_json

Another command of interest is "getbase", which the web interface uses to set the status colors. It returns one of these states:

        ALARM, SERVICEDUE, EXERCISING, RUNNING, RUNNING-MANUAL, OFF, or READY

The commands the web interface accepts are listed in the `COMMANDS` table near the top of [genserv.py](https://github.com/jgyates/genmon/blob/master/genserv.py); most are passed to genmon, where they are listed in `ProcessCommand` in [genmon.py](https://github.com/jgyates/genmon/blob/master/genmon.py).

### Commands that change something (POST and the CSRF token)

Commands that change something (for example `setquiet`, `setremote`, `setexercise`, `settime`, `sendregisters`) must be sent as a POST request with the web interface's CSRF token in an `X-CSRFToken` header, with or without a login. Read the token from `/cmd/csrf_token`, which returns `{"csrf_token": "..."}`. The command's value is sent as a form field with the command's name. A request without the token is refused with `{"error": "CSRF validation failed"}`. Without a login, for example:

        TOKEN=$(curl -s http://192.168.1.10:8000/cmd/csrf_token | python3 -c 'import json, sys; print(json.load(sys.stdin)["csrf_token"])')
        curl -X POST -H "X-CSRFToken: $TOKEN" http://192.168.1.10:8000/cmd/settime

A read only login can only send `sendregisters` and `sendlogfiles` (the others answer "Read Only Mode" or "Access denied").

### Commands in a URL (GET with the token)

Before version 2.0.3 a command could be sent as a plain URL, for example `http://192.168.1.10:8000/cmd/setremote?setremote=start`. That URL now answers `{"error": "Use POST with the X-CSRFToken header, ..."}`, because any web page you visit could make your browser load it and start the generator. For tools that can only call a URL (home automation "HTTP request" actions, shortcuts, bookmarks), add the CSRF token to the URL as `csrf_token`:

        http://192.168.1.10:8000/cmd/setremote?setremote=start&csrf_token=<token>

Get the token once by opening `/cmd/csrf_token` in a browser (log in first if a login is set up). The token is the same for every request and only changes if the web interface's secret key changes. Another web site can not read the token, so it can not make a URL like this. If a login is set up, the tool must also be logged in (keep the session cookie, see below). The token gives access to these commands, so keep it as private as a password: a URL with the token may be saved in browser history or in the tool's settings and logs.

### Secure HTTP (HTTPS) with a login

If you set up secure HTTP with a username and password, log in first and keep the session cookie for the following requests. With HTTPS the web interface uses port 443 unless you set a different port, and the plain HTTP port only answers with a redirect to HTTPS. By default genmon uses a self signed certificate, so certificate checks are turned off below (`verify = False`, `curl -k`).

In Python, with the requests library:

```python
#!/usr/bin/env python3
# Read genmon data from the web interface with a login (HTTPS)
import json

import requests
import urllib3

# genmon uses a self signed certificate by default
urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)

BASE_URL = "https://192.168.1.10"  # add the port if it is not 443, e.g. "https://192.168.1.10:8443"
USERNAME = "myusername"
PASSWORD = "mypassword"
MFA_CODE = ""  # only if MFA is enabled: the current code from your authenticator app

with requests.Session() as session:
    session.verify = False

    # log in: the same form the login page sends
    r = session.post(BASE_URL + "/", data={"username": USERNAME, "password": PASSWORD}, timeout=10)
    r.raise_for_status()
    if MFA_CODE:
        r = session.post(BASE_URL + "/mfa", data={"code": MFA_CODE}, timeout=10)
        r.raise_for_status()

    # read: a GET of /cmd/<command>. If the login failed, the answer is the
    # login page (HTML), not JSON
    r = session.get(BASE_URL + "/cmd/status_json", timeout=10)
    r.raise_for_status()
    try:
        status = r.json()
    except ValueError:
        raise SystemExit("Login failed: check the username, password (and MFA code)")
    print(json.dumps(status, indent=2))

    # change something: a POST with the CSRF token (here: set the generator's
    # clock to the Pi's time). A command with a value sends it as a form field
    # with the command's name, e.g. data={"setquiet": "on"}
    token = session.get(BASE_URL + "/cmd/csrf_token", timeout=10).json()["csrf_token"]
    r = session.post(BASE_URL + "/cmd/settime", headers={"X-CSRFToken": token}, timeout=10)
    r.raise_for_status()
    print(r.text)
```

With curl, log in once and keep the session cookie in a file (`-c` saves it, `-b` sends it). Note that `curl -u` (HTTP basic authentication) does not work, because the login is a form. The cookie file allows access to genmon, so keep it private.

```bash
# log in
curl -k -c cookies.txt -o /dev/null -d "username=myusername" -d "password=mypassword" https://192.168.1.10/
# read
curl -k -b cookies.txt https://192.168.1.10/cmd/status_json
# change something: a POST with the CSRF token (here: set the generator's clock)
TOKEN=$(curl -sk -b cookies.txt https://192.168.1.10/cmd/csrf_token | python3 -c 'import json, sys; print(json.load(sys.stdin)["csrf_token"])')
curl -k -b cookies.txt -X POST -H "X-CSRFToken: $TOKEN" https://192.168.1.10/cmd/settime
# a command with a value sends it as a form field with the command's name
curl -k -b cookies.txt -X POST -H "X-CSRFToken: $TOKEN" -d "setquiet=on" https://192.168.1.10/cmd/setquiet
```

If MFA is enabled, send the code after the login with `curl -k -b cookies.txt -c cookies.txt -o /dev/null -d "code=123456" https://192.168.1.10/mfa`.

## Extend genserv.py

You can also extend the server urls provided by the internal web server (Flask server).

genserv.py will look for a file in the genmon folder named genservext.py, if it is present it will import that file.

The file genservext.py should look something like this:

```python
from __main__ import app, ServePage


# -------------------------------------------------------------------------------
@app.route("/testit", methods=["GET"])
def testit():
    return ServePage("myhtml.html")
```

This will load the file myhtml.html from the ./genmon/static folder if you use the http://192.168.1.10:8000/testit URL. ServePage applies the same login rules as the rest of the genmon web interface: if a login is configured and the user has not logged in (including the MFA step, if MFA is enabled), the login page is shown instead.

From here you can create a new html (myhtml.html) in the ./genmon/static folder that loads a javascript (also in the static folder) file and add additional python commands (GPIO, etc) to genservext.py.

Notes:

- Routes that return their own data (instead of calling ServePage) are not protected by the genmon login, so do not use them to expose controls you would not want available without logging in.
- genserv.py rejects POST, PUT and DELETE requests that do not include the X-CSRFToken header. If your page sends these requests, read the token from the `/cmd/csrf_token` URL, which returns `{"csrf_token": "..."}`, and send it in the X-CSRFToken header.

## Extend genmon.py

Similar to the above method, this approach allows you to extend genmon by monitoring and acting on commands sent to genmon by the socket interface. genmon.py will look for a file in the genmon folder named genmonext.py, if it is present it will import that file and load a python class named GenmonExt. For external command received on the socket interface, genmon will call the GenmonExt member function named PreProcessCommand. Here is an example genmonext.py:


```python
    from genmonlib.mysupport import MySupport


    #------------ GenmonExt class --------------------------------------------------
    class GenmonExt(MySupport):
        def __init__(self,
            log = None):

            self.log = log

            self.LogError("GENMONEXT Loaded")
            # init class

        #-------------------------------------------------------------------------------
        # called before any command is processed
        def PreProcessCommand(self, command_string):

            try:
                # parse command
                if not isinstance(command_string, str):
                    # invalid command
                    return
                if not command_string.lower().startswith("generator:"):
                    return

                if not "setremote=" in  command_string.lower():
                    return
                if "=starttransfer" in command_string.lower():
                    return
                if "=start" in command_string.lower():
                    # start command
                    self.LogError("Set remote start")
                    return
                if "=stop" in command_string.lower():
                    # stop command
                    self.LogError("Set remote stop")
                    return
            except Exception as e1:
                self.LogErrorLine("Error in PreProcessCommand: " + str(e1))
            return
```
**NOTE**: This interface does not allow commands to be changed, only monitored.

## Adding Buttons to the Maintenance page

To add buttons to the Maintenance page you can create a JSON formatted file formatted as described [here](https://github.com/jgyates/genmon/wiki/Appendix-N-Genmon-Supporting-Other-Controller-Types#buttons). Then place the file in the ~./genmon/data/commands folder and add the base file name (i.e. filename.json) in the /etc/genmon/genmon.conf file like this:

     import_buttons=myfilename.json

You can import multiple files by separating the file names with a comma. An example is shown [here](https://github.com/jgyates/genmon/blob/master/data/commands/example_button.json)