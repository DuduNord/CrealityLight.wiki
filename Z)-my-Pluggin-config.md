### out of OctoPrint : TurnOff service (not needed but also work) : 
https://www.instructables.com/Simple-Raspberry-Pi-Shutdown-Button/ with :
``` import RPi.GPIO as GPIO
import os

gpio_pin_number=36
GPIO.setmode(GPIO.BOARD)
GPIO.setup(gpio_pin_number, GPIO.IN, pull_up_down=GPIO.PUD_DOWN)
try:
    GPIO.wait_for_edge(gpio_pin_number, GPIO.RISING)
    os.system("sudo shutdown -h now")
except:
    pass
GPIO.cleanup() 
```
Note : the cleanup command may make some strange things when the RPI does turn of, like restarting LEDs or relay

### AutoBIM
A bed tramming utility for OctoPrint using ABL. Does 

### Autoscroll (0.0.3) 
Turn on/off terminal autoscroll when scrolling up/down. No config.
### Bed Visualizer (1.0.0) (not activated)
GCODE WITH PREVIOUS CREALITY FIRMWARE THAT HAD A 5*5 BLT MESH ON EACH PRINT :
```G28            ; home all axes
M190 S50  ; (optional) wait for the bed to get up to temperature
M109 S180   ; (optional) Set target temperature and wait (if heating up)
M155 S30   ; reduce temperature reporting rate to reduce output pollution
@BEDLEVELVISUALIZER	; tell the plugin to watch for reported mesh
G29
M155 S3     ; reset temperature reporting
M190 S0  ; (optional) wait for the bed to get up to temperature
M109 S0  ; (optional) Set target temperature and wait (if heating up)
G28            ; home all axes
```

### BetterHeaterTimeout (1.3.0) 
Turns off heaters after specified time being on and unused. Timout at 300s for Bed and Hotend.
### Creality-2x-temperature-reporting-fix (0.0.4) 
Fixes the temperature reporting from Creality printers. No config
### Dashboard (1.19.5) 
A dashboard tab for Octoprint
### DisplayLayerProgress Plugin (1.25.4) (not installed)
All by default 
### Emergency Stop Simplified (0.1.1) 
Simple plugin reacting to a physical emergency stop button. Should be configured as BCM but you cansearch "GPIO.setmode(GPIO.BCM)". Need to configure the pin as BCM = 26 (GPIO=37)
```
sudo nano ~/oprint/lib/python3.7/site-packages/octoprint_emergencystopsimplified/__init__.py
```
### Exclude Region (0.3.0) 
Adds the ability to prevent printing within rectangular or circular regions of the currently active gcode file. All by default 
### Floating Navbar (0.3.4)
Simple plugin that makes the navbar float and always display on top. No config
### Fullscreen Plugin (0.0.6) 
Open webcam in fullscreen mode
### LightsOut (0.1.2) (Removed)
All by default 
### GPIO Control (1.0.1) (cannot be installed)
### GPIO Shutdown (1.0.4)  > to be changed for "ShutdownButtonLEDBuzzer" ?
A plugin that shutdown the Rasperry Pi if you connect ground to one of the selected GPIO ports. Should be in BCM mode from the beggining. You can check in :
```
sudo nano ~/oprint/lib/python3.7/site-packages/octoprint_GPIOShutdown/__init__.py
```
### InlineConfirm (1.1.4)
Removes the confirm dialogs from the print state controls and replaces them with clicking the button twice.
### LED Strip Control (0.3.7) (not installed)
Control RGB LED Strips via your Raspberry Pi and GCode.
### LightsOut (0.1.2) (not installed)
Automatically shuts off lights after some delay when printing completes
### Multi Colors (1.0.17)
Inject GCODE at specified layers to allow multi color printing.
### OctoKlipper (0.3.2) (not installed)
A plugin for a better integration of Klipper into OctoPrint.
### Octolapse (0.4.1) (disabled for the moment)
Create stabilized timelapses of your 3d prints. Highly customizable, loads of presets, lots of fun.
### OctoLight (0.1.1) (not installed, replace by OctoRelay)
### OctoRelay (1.2.0) 
A plugin, that add's buttons to the navbar, toggleing GPIO on the RPi. It can be used for turning on and off relays. Seems to be in BCM mode. 
Pin 38 not inverted
```
sudo nano ~/oprint/lib/python3.7/site-packages/octoprint_octorelay/__init__.py
```
### Octoprint-Display-ETA (1.1.3) (not installed)
### Print Scheduler (0.0.4)
Plugin that allows to schedule prints to run at a specified time.
### PrintTimeGenius Plugin (2.2.8)
Use a gcode pre-analysis to provide better print time estimation
### PSU Control (0.1.11)
Control ATX/AUX power supply.
GPIO mode : "Board" with pin 37 (inverted)
Automatic turn on with connect when power on and off with 5mn delay and 50° limit
This pluggin seesm to work in BCM as it convert to BCM. 
```
sudo nano ~/oprint/lib/python3.7/site-packages/octoprint_psucontrol/__init__.py
```
### Safety Printer (1.1.0) (disabled)
This plugin interfaces with Safety Printer MCU to improve your printer's safety. But on my printer the connection does not work. Not sure what is this safety CPU...
### Simple Emergency Stop (1.0.4)
A simple plugin that add an emergency stop buton on NavBar.
Gcode M112 with big button
### Smart Filament Sensor (1.1.5.3) (disabled)
A plugin to directly add Smart Filament Sensors like BigTreeTech Smart Filament Sensor to Octoprint.
### Tab Order (0.5.12)
Simple plugin to allow reordering of tabs within OctoPrint.
assigned tab : gcodeviewer : far fa-eye // control : fas fa-expand-arrows-alt // temperature : fab fa-hotjar // bedvisu : fas fa-balance-scale // webcamtab : fas fa-video // octolapse : fas fa-fighter-jet
hidden tab : terminal : fas fa-edit //  timelapse : fas fa-fighter-jet // plugin_multi_colors : fas fa-database
### Top Temp (0.0.1.7)
Show the temperatures of everything in the navbar/topbar of OctoPrint. It can display the hotend, chamber, all tools/hotends and also add an unlimited number of your own “top widgets” for example showing cpu temperature, fan speed - well anything that is a number (for now) that you can get back from running a command.
### WebcamTab (0.2.0)
Show webcam stream in separate tab

_**To be checked: **_
# ShutdownButtonLEDBuzzer : add busser + LED + off button on the PI > 
# Physical Button : Add physical buttons to OctoPrint
# OctoPrint-LightControls : Adds easily configurable PWM Light controls to Octoprint Control Tab, but not easy as a PWM signal may not pass to the ATTINY
# The Spaghetti Detective : to detect if the print has failed (need an account on their server)


### List of path to change the GPIO mode (BCM of BOARD) :
```
nano ~/oprint/lib/python2.7/site-packages/octoprint_GPIOShutdown/__init__.py
nano ~/oprint/lib/python2.7/site-packages/octoprint_emergencystopsimplified/__init__.py
nano ~/oprint/lib/python2.7/site-packages/octoprint_octolight/__init__.py
nano ~/oprint/lib/python2.7/site-packages/octoprint_psucontrol/__init__.py
```

BACKUP : list of plugin detected when I run the Python3 upgrade (https://octoprint.org/blog/2020/09/10/upgrade-to-py3/)  > should be in line with the list that has been updated in this page. Plugins installed and detected :

- DisplayLayerProgress Plugin
- GPIO Control
- Creality-2x-temperature-reporting-fix
- Fullscreen Plugin
- Top Temp
- Tab Order
- Emergency Stop Simplified
- Autoscroll
- BetterHeaterTimeout
- OctoKlipper
- WebcamTab
- InlineConfirm
- Bed Visualizer
- Smart Filament Sensor
- LED Strip Control
- Simple Emergency Stop
- Octoprint-Display-ETA
- LightsOut
- Multi Colors
- Exclude Region
- GPIO Shutdown
- Floating Navbar
- PSU Control
- OctoLight
- Octolapse

## instal Octodash
Start from fresh Octoprint through the official pi installer
install the LCD drivers with this tutorial > https://forums.raspberrypi.com/viewtopic.php?t=238060
install manually Octodash with  > https://github.com/UnchartedBull/OctoDash/wiki/Installation#manual-installation
but get only a line on top left of the screen > need to check "Cannot open display, Xinit failing" at https://github.com/UnchartedBull/OctoDash/wiki/Troubleshooting