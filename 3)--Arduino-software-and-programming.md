The code is in this project.
The program does make this : 
* the MCU does copy the relay and LED to the output, a simple path through.
* the MCU does also sense the local push button and activate the LED localy. No need to go back to the printer or to start it if we want to check what's is going on in the light. The board can drive 3 power LEDs and the extruder LED. 
> 1 push turn ON the first 24V power LED, another push to turn it off. 

> 2 push for the 2nd 24V power LED, 

> 3 push for the extruder LED (5V). This LED is not driven by the PI, just through the push button

> the 3rd 24V power LED is not implemented in this code becasue the PI can only drive 2 power LEDs. But this is easy to implement it, if you want the RPI to drive 2 power LEDs at the same time but if the button does activate only one power LED.

The RPI extinction is also selected through the push button :
> 4 push will turn off the RPI when the relay is turned off. this is when the print will end in the night > the RPI will then turn itself off

> 5 push does turn off the RPI off immediately but the arduino waits some time before turning off the printer. This is to cool down the bed and extruder. The timing is fixed in the code, can be changed. But you have to be sure that this timing is long enough for you. Be careful, even if your RPI is printing, it will be turned off and your print will be halted, with no way to recover.

> long push : immediately turn off the RPI and the printer, whatever it does (no cool down). The action is performed when the button is released. it does mean that if, by mistake you make a long press, you can stay here 1h~2h and wait the print to finish. But if you remove your finger > STOP.


Few hints :
1) during startup the Octoprint output signal is not activated. The ATTINY has to wait this signal to go to "1" before turning on the printer or considering a PI turn-off. If the ATTINY does not wait, it will consider the PI as OFF and then will turn it off immediately.
...

**What I used :**

* Visual Studio Code to write in C
* Arduino to compile and program
* this link to setup the ATTINY1614 into arduino : https://create.arduino.cc/projecthub/john-bradnam/using-the-new-attiny-processors-with-arduino-ide-612185
* this link to create my own UPDI programmer with an Arduino nano and the cap on the RESET pin : https://www.hackster.io/john-bradnam/create-your-own-updi-programmer-1e55f1
* this github project from Spence Konde (aka Dr. Azzy) : https://github.com/SpenceKonde/megaTinyCore
