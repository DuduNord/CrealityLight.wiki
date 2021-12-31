To mount everything on the printer, I made some stuff:
1) RPI support with the touchscreen (as I plan to implement a touch screen) : https://www.thingiverse.com/thing:3030160
- quite interesting as we can also find the version for the RPI4
- the sole drawback is that the 2 "U" pieces are not flexible and do not hold properly the plastic back of the PI. 
2) a support for my 5V power supply using a "mEZS91202A" (12v~36V to a USB connector from MPS) (see the Freecad model and the corresponding STL
- the module is also perfect to connect your mobilephone and get a fast charge. I use it in my car...
3) a plastic support for the emergency push button. The Freecad model is in copy with the STL. 
- the model is not perfect, and I would have to modify it a bit. So please make a try and change what you need.
4) the support for the RPI Camera : https://www.thingiverse.com/thing:3294512

The ATTINY board will be mounted on the back of the PI. See below how to connect the different sensors and LEDs/relay : 
![](https://github.com/DuduNord/CrealityLight/blob/main/For_Wiki/CrealityLightConnection.png)

As I said the relay is inside the 24V PSU. From there, 5 wires goes out to the main board :
1) the 2 main wires to power-up the printer (24V from the relay and GND from the power supply)
2) 2 more wires, both from the power supply, to power up my "mEZS91202A" and the RPI with a clean and permanent 24V
3) the relay wire, to be driven by (from) the ATTINY. 
![](https://github.com/DuduNord/CrealityLight/blob/main/For_Wiki/RelayCreality.png)

I have been able to pass these wires in the middle of the printer (I have a Creality 3V2) in a small gap between the power supply enclosure and the middle horizontal rail.
I also have in this small gap the SmartSensor cable, an my LED cables. 
Everything to the ATTINY.