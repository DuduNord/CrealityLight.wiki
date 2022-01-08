No real issue with octoprint. Just have one printing issue, where my extruder is constantly blocked with no reason. After removing everything, I guess that I did not screw everytihng properly becasue I got a lot of material around. I guess also that my hothend is going too hot.... I have then tried to change everything, more especially the temperature sensor, but... i break my motherboard by remounting everything (I swapped the BLTOUCH connector, creating a short between VCC and GND... a tragicaly common error) and I am waiting the V4.2.7. 50€ on the web when my friend got it for 18€ around 1yr and half ago. Component issue ? is it due to the STM ?? 

Anyway, I need to change the board and then think about the firmware to install. Then I found the perfect [youtube video](https://www.youtube.com/watch?v=IqZKnMexr8E) from [JSTECH](https://www.youtube.com/channel/UCEnNq7HN3JwuOjVAEmzGEbw) describing Christophe's firmware and addons [here ](https://github.com/tititopher68-dev/Marlin).

So let's try !!! 
1. I take the configuration for the UBL+BLTouch on the dedicated connector (\Marlin-Ender_3_V2_Extensible_UI\Configuration_Files\UBL-BLTouch-10x10\Avec BLT sur connecteur propre\v427)
2. Copy the 2 files in the Marlin folder and compile
3. Copy the BIN file and also the folder for the display (do not forget to flash also the display)
And it works !! Easier bed leveling with a better display, auto PID tuning for the bed and the hotend... Perfect !!

And then add the script in Cura to get the layer info on the screen. Small reminder, I also need to find an easy way to change filament in Cura or in Octoprint....

# Beggining of the print : 


# End of the print :
Melody 

My Hothend issue here :
![](https://github.com/DuduNord/CrealityLight/blob/main/For_Wiki/Issue1.jpg)
![](https://github.com/DuduNord/CrealityLight/blob/main/For_Wiki/Issue2.jpg)
![](https://github.com/DuduNord/CrealityLight/blob/main/For_Wiki/Issue3.jpg)