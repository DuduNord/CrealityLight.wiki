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

### Autoscroll (0.0.3) 
### Bed Visualizer (1.0.0) 
GCODE :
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
Timout at 300s
### Creality-2x-temperature-reporting-fix (0.0.4) 
### DisplayLayerProgress Plugin (1.25.4) 
All by default 
### Emergency Stop Simplified (0.1.1) 
### Exclude Region (0.3.0) 
All by default 
### Floating Navbar (0.3.4)
### Fullscreen Plugin (0.0.6) 
### LightsOut (0.1.2) (Removed)
All by default 
### GPIO Control (1.0.1) 
### GPIO Shutdown (1.0.4) 
### InlineConfirm (1.1.4)
### LED Strip Control (0.3.7)
### LightsOut (0.1.2)
### Multi Colors (1.0.17)
### OctoKlipper (0.3.2)
### Octolapse (0.4.1) 
### OctoLight (0.1.1)
Pin 38 not inverted
### Octoprint-Display-ETA (1.1.3)
### PSU Control (0.1.11)
GPIO mode : "Board" with pin 37 (inverted)
Automatic turn on with connect when power on and off with 5mn delay and 50° limit
### Simple Emergency Stop (1.0.4)
Gcode M112 with big button
### Smart Filament Sensor (1.1.5.3)
### Tab Order (0.5.12)
assigned tab : gcodeviewer : far fa-eye // control : fas fa-expand-arrows-alt // temperature : fab fa-hotjar // bedvisu : fas fa-balance-scale // webcamtab : fas fa-video // octolapse : fas fa-fighter-jet
hidden tab : terminal : fas fa-edit //  timelapse : fas fa-fighter-jet // plugin_multi_colors : fas fa-database
### Top Temp (0.0.1.7)
### WebcamTab (0.2.0)

_**To be checked: **_
AutoBIM / Physical Button / OctoPrint-LightControls

### InlineConfirm and GPIO shutdown to be installed
### need to check OctoRelay to replace octoLight

### List of path to change the GPIO mode (BCM of BOARD) :
```
nano ~/oprint/lib/python2.7/site-packages/octoprint_GPIOShutdown/__init__.py
nano ~/oprint/lib/python2.7/site-packages/octoprint_emergencystopsimplified/__init__.py
nano ~/oprint/lib/python2.7/site-packages/octoprint_octolight/__init__.py
nano ~/oprint/lib/python2.7/site-packages/octoprint_psucontrol/__init__.py
```

### Safety Printer
### Print Scheduler
### PrintTimeGenius
### Dashboard
### The Spaghetti Detective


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