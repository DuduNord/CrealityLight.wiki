The idea is simple : add some light but the most important thing, add a turn ON/OFF system. Why just not use the Octoprint pluggins ? Good question. 
1) Well, I would like also to add a simple LED on the extruder, to help me to insert the new filament. Right now, when the light is low, it can take me some time. As I am working then on the printer, I am not in front of my laptop to turn on the LED. Well I could turn it on "before" changing the filament. Right.
1) Also I want my PI to turn on/off the printer when the print is finished (during the night for example). But I also want to turn off the PI at the same time. I only found a pluggin that turn off the PI through a GPIO, but no pluggin that turn off the PI then.
1) And last point, i had to make a "power" board to drive the relay and the LEDs... and generate a 5V for the PI.

So I decided to make something with an arduino, as I know this MCU and already worked on this.
