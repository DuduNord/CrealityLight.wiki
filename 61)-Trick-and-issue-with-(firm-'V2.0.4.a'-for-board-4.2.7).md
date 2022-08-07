No real issue with octoprint. Just have one printing issue, where my extruder is constantly blocked with no reason. After removing everything, I guess that I did not screw everytihng properly becasue I got a lot of material around. I guess also that my hothend is going too hot.... I have then tried to change everything, more especially the temperature sensor, but... i break my motherboard by remounting everything (I swapped the BLTOUCH connector, creating a short between VCC and GND... a tragicaly common error) and I am waiting the V4.2.7. 50€ on the web when my friend got it for 18€ around 1yr and half ago. Component issue ? is it due to the STM ?? 

Anyway, I need to change the board and then think about the firmware to install. Then I found the perfect [youtube video](https://www.youtube.com/watch?v=IqZKnMexr8E) from [JSTECH](https://www.youtube.com/channel/UCEnNq7HN3JwuOjVAEmzGEbw) describing Christophe's firmware and addons [here ](https://github.com/tititopher68-dev/Marlin).

So let's try !!! 
1. I take the configuration for the UBL+BLTouch on the dedicated connector (\Marlin-Ender_3_V2_Extensible_UI\Configuration_Files\UBL-BLTouch-10x10\Avec BLT sur connecteur propre\v427)
2. Copy the 2 files in the Marlin folder and compile
3. Copy the BIN file and also the folder for the display (do not forget to flash also the display)
And it works !! Easier bed leveling with a better display, auto PID tuning for the bed and the hotend... Perfect !!

And then add the script in Cura to get the layer info on the screen. Small reminder, I also need to find an easy way to change filament in Cura or in Octoprint....

# Beggining of the print : 
; BED LEVELING
M280 P0 S160 ;
G4 P100 ;
G28 ; Autohome
G29 P1 ; Effectue un Mesh
G29 P3 T ; Calcul des points à interférer et complète les points manquants
G29 S0 ; stocke le Mesh
G29 A ; Active l’UBL
G29 L0
G29 J2 ; Ajuste le Mesh à la géométrie du Bed
G29 F 2 ; en option :la correction se fera sur les 2 premières couches
; Melody 
M300 S294 P220 ;N1 D4 1/8
M300 S20000 P20
M300 S311 P220 ;N2 D#4 1/8
M300 S20000 P20
M300 S330 P220 ;N3 E4 1/8
M300 S20000 P20

ANCIENNE CONFIG
M104 S180 ;pre-heat to 180C
M105 ;not sure if this is necessary
M190 S{material_bed_temperature}
M109 S{material_print_temperature}
M82

; Ender 3 Custom Start G-code
G92 E0 ; Reset Extruder
G28 ; Home all axes

G29 ; Auto bed leveling
G1 Z2.0 F3000 ; Move Z Axis up little to prevent scratching of Heat Bed
G1 X0.1 Y20 Z0.3 F5000.0 ; Move to start position
G1 X0.1 Y200.0 Z0.3 F1500.0 E15 ; Draw the first line
G1 X0.4 Y200.0 Z0.3 F5000.0 ; Move to side a little
G1 X0.4 Y20 Z0.3 F1500.0 E30 ; Draw the second line
G92 E0 ; Reset Extruder
G1 Z2.0 F3000 ; Move Z Axis up little to prevent scratching of Heat Bed
G1 X5 Y20 Z0.3 F5000.0 ; Move over to prevent blob squish




# End of the print :
Melody 
M300 S294 P220 ;N1 D4 1/8
M300 S20000 P20
M300 S311 P220 ;N2 D#4 1/8
M300 S20000 P20
M300 S330 P220 ;N3 E4 1/8
M300 S20000 P20

My Hothend issue here :
![](https://github.com/DuduNord/CrealityLight/blob/main/For_Wiki/Issue1.jpg)
![](https://github.com/DuduNord/CrealityLight/blob/main/For_Wiki/Issue2.jpg)
![](https://github.com/DuduNord/CrealityLight/blob/main/For_Wiki/Issue3.jpg)