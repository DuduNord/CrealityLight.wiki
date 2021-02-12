The code is in this project.
The program does make this : 
* the MCU does copy the relay and LED to the output, a simple path through.
* the MCU does also sense the local push button and activate the LED localy. No need to go back to the printer or to start it if we want to check what's is going on in the light. The board can drive 3 power LEDs and the extruder LED. 
> 1 push turn ON the first power LED, another push to turn it off. 

> 2 push for the 2nd power LED, 

> 3 push for the extruder LED. 

> the 3rd power LED is not implemented in this code becasue the PI can only drive 2 power LEDs. But this is easy to implement it, if you want the RPI to drive 2 power LEDs at the same time but if the button does activate only one power LED.

The RPI extinction is also selected through the push button :
> 4 push will turn off the RPI when the relay is turned off. this is when the print will end in the night > the RPI will then turn itself off

> 5 push does turn off the RPI off immediately but wait some time before turning off the printer. This is to cool down the bed and extruder. The timing is fixed in the code, can be changed. But you have to be sure that this timing is long enough for you. Be careful, even if your RPI is printing, it will be turned off and your print will be halted, with no way to recover.

> long push : immediately turn off the RPI and the printer, whatever it does (no cool down). The action is performed when the button is released. it does mean that if, by mistake you make a long press, you can stay here 1h~2h and wait the print to finish. But if you remove your finger > STOP.


Few hints :
1) during startup the RPI does activate the pins during some seconds, before Octoprint start. Then your light and the printer will start few seconds, during the boot. then the PI will turn them off. To avoid this, the arduino has to sense the pin and wait the relay to go low before starting the main loop.
1) same during shutdown, the PI does activate the outputs. So your PI will turn off the printer but the printer will be ON again when the RPI shuts down. This is absolutely not what the board should do. The main issue is that the ATTINY has NO way to know id the RPI is simply turning on the printer or is shutting down. This is something to improve in a potential next version.
1) if the PI is not connected or does not boot, the ATTINY must have to start the relay. Otherwise the printer will never work. With the sensing/waiting portion, we have to "manually" start it. This is an extra test during the initial configuration.

**What I used :**

* Visual Studio Code to write in C
* Arduino to compile and program
* this link to setup the ATTINY1614 into arduino : https://create.arduino.cc/projecthub/john-bradnam/using-the-new-attiny-processors-with-arduino-ide-612185
* this link to create my own UPDI programmer with an Arduino nano and the cap on the RESET pin : https://www.hackster.io/john-bradnam/create-your-own-updi-programmer-1e55f1
* this github project from Spence Konde (aka Dr. Azzy) : https://github.com/SpenceKonde/megaTinyCore
