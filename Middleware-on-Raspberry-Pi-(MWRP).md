# Middleware on Raspberry Pi

## Command Line Arguments

### Gui
Usage: `-gui`

_Displays a minimalistic (and unfinished) GUI for debugging purposes._ 

_Currently it only displays pressure and temperature values. Positioning via Bluetooth beacons is also available but very inaccurate._

_Where the GUI is displayed depends on a few factors. If used via `ssh -X <host>` on a device that runs Linux and supports X11 forwarding, the GUI is forwarded to the users device. If the Raspberry Pi has a display, the GUI can be displayed on that display by calling `export DISPLAY=:0` before starting the application._

### No Server
Usage: `-noserver`

_This option disables pushing data to the server's message queue._

_Actually this argument is not necessary since the application simply continues if a connection to the server can not be established. With this option, the application simply doesn't even try to connect to the server._

### Game Controller
Usage: `-gctrl`

_Enables the game controller module._

_The application pushes data to a game controller host. The host, port, key bindings and sensitivity of the game controls can be configured in [gamecontroller.properties](./Middleware-GameController-Properties)_

### Game Controller with configuration interface
Usage: `-gctrlwww`

_Enables the HTTP/Rest interface for the game controller configuration. `-gctrl` is implicitly active if this option is active._

_The HTTP/Rest interface is available on port 8080 and can be used to rebind keys for the game controls during runtime. Pressing `Save Config` writes these values to gamecontroller.properties so they'll persist through reboots._