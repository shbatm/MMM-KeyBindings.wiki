## <a name="WhyFire"></a>Why Fire Stick?

The Amazon Fire Stick remote controls are simple 6-button + D-pad remotes that will connect easily to the Raspberry Pi Zero W and Raspberry Pi 3 built-in Bluetooth and act as an input device with no additional software. They're also cheap, and I've picked them up on eBay for as little as $10. You don't just have to use a Fire Stick remote though, any bluetooth or wireless presentation "clicker" or remote would work great; you just need to update the key map in the config. See: [Setting Up the Remote](https://github.com/shbatm/MMM-KeyBindings/wiki/Remote-Setup).

<img src="https://raw.githubusercontent.com/shbatm/MMM-KeyBindings/master/img/fire_stick_remote.jpg" width="300">

## <a name="WhyPython"></a>Why python-evdev?

This module uses a separate Python script that runs in the background on the server and monitors the input device file for events. This method is used to capture input from the remote because (a) not all buttons are passed to the browser as keyboard events and (b) some that do get passed to the browser can't have their default function overridden.  Initially, the plan was to just create a module to capture keystrokes in the browser via pure JS; however, only the directional pad of the remote was passed as keystrokes. In addition, not only would the "Home" button not appear as a key press, it would also re-direct to the browser's homepage.

The method used in this module uses `python-evdev`, a python module which hooks into `evdev`, a Linux system subprocess that can receive events from an input device, such as the remote (or standard keyboards and mice). 

The script in this module runs in the background and monitors for input events via the input device handler's event file. It then processes these events as key presses and sends them to the MagicMirror via an HTTP GET call to the "Notify Server".

The script has a normal mode, which waits for both a `KEY_DOWN` and a `KEY_UP` event and then sends a `KEY_PRESSED` notification to the Mirror. It will also monitor the duration of the key press and will send `KEY_LONGPRESSED` if the button was held for longer than the set threshold.  This is useful for performing different tasks based on short and long key presses.  `rawMode` can also be enabled to send the individual `KEY_DOWN`, `KEY_UP`, and `KEY_HOLD` events to the Mirror.

The script runs using PM2 to monitor and reload if necessary.

#### Python Script Options
All of the options below can be set using the module config except debug mode. This table provided for debugging purposes if you need to run the script stand-alone.

| Arguement         | Description
|-------------------|-----------------
|`-a DEVICEALIAS`, <br />`--alias DEVICEALIAS` | Common name of the Bluetooth Device. *Note:* `-e` and `-b` options are not required if `-a` is used.
|`-e EVENTPATH`, <br /> `--event EVENTPATH` | Path to the evdev event handler, e.g. /dev/input/event0
|`-b DEVICE`, <br /> `--bluetooth DEVICE` | MAC Address of the Bluetooth Device to bind to.
| `-n`, `--no-grab`     | By default, this script grabs all inputs from the device, which will block any commands from being passed natively. Use -n to disable
| `-r`, `--raw`         | Enables raw mode to send individual KEY_UP, KEY_DOWN, KEY_HOLD events instead of just KEY_PRESSED and KEY_LONGPRESSED.
| `-l TIME`, <br /> `--long-press-time TIME`  | Duration threshold between KEY_PRESSED and KEY_LONGPRESSED in seconds (as float). Default is 1.0s
| `-s SERVER`, <br /> `--server SERVER`   | Server URL to push events.
| `-d`, `--debug`    | Enables debugging mode which will print out any key events
| `-v`, `--verbose`  | Enables verbose debugging mode which will print out more info. Requires `-d`, `--debug` flag

## <a name="WhyNotify"></a>Why a Notify and Relay Server?

First, what is a "Notify" server?  This is simply an extra route added to the MagicMirror which takes in URL based notifications in the following form:
```
HTTP GET: http://localhost:8080/MMM-KeyBindings/notify?notification=##NOTIFICATION-TITLE##&payload=##JSON.STRINGIFY'D-PAYLOAD##
```

The purpose of the "Notify" server is two-fold: (1) it allows the python daemon to communicate easily with the MagicMirror and (2) if `enableRelayServer` is enabled in the config, it will accept URL notifcations and re-broadcast them internally to other modules.  This is useful for controlling other modules from an external source such as through an [ISY](https://www.universal-devices.com/residential/isy994i-series/) [Network Resources](https://wiki.universal-devices.com/index.php?title=ISY-994i_Series_INSTEON:Networking#Network_Resources).

**Example to fake a "Enter" keypress over the network:**
```shell
http://mirror_ip:8080/MMM-KeyBindings/notify?notification=KEYPRESS&payload=%7B%22KeyState%22%3A%20%22KEY_PRESSED%22%2C%20%22Duration%22%3A%200.0%2C%20%22KeyName%22%3A%20%22Enter%22%7D

// payload parameter is a url-encoded JSON string:
{"KeyState": "KEY_PRESSED", "Duration": 0.0, "KeyName": "Enter"}
```
