Like most of you, if I connect my Octorint to the Creality (or any other printer, i guess), the 5V from the RPI is feeding the printer motherboard. With my system, this does happen when the octoprint is booting > the printer should not be powered-up until I ask to turn it on through the web server page. To avoid this : 

1- You can cut the 5V trace on the RPI board. but I would not recommend this permanent modification.

2- Then like most of you, I try to put a tape into my male USB connector to avoid the 5V connection. But I hate this, this is not easy, you cannot remove the USB cable without any risk that the tape is moving, etc.

Then I found this useful library : https://github.com/mvp/uhubctl. It does allow to turn off **by software** the 5V power out of your USB port. Be careful because it does also control the wifi/ethernet power. So make sure you are not turning off your wifi... :-)

My installation, following this website:
```
sudo apt-get install libusb-1.0-0-dev
git clone https://github.com/mvp/uhubctl
cd uhubctl
```
in ~/uhubctl folder : 
```
make
```
then "sudo make install" does give me 2 lines, seems that I do not ask to compile the right folder or right way > it does give me :
```
install -m 755 -d /usr/sbin
install -m 755 uhubctl /usr/sbin
```
Then I type 
```
sudo install -m 755 uhubctl /usr/sbin
```
Now everything should be installed. You can then check if it does work by using :
```
sudo uhubctl
```
It should list all the ports available in the RPI3B+ :
```
Current status for hub 1-1.1 [0424:2514, USB 2.00, 3 ports, ppps]
  Port 1: 0503 power highspeed enable connect [0424:7800]
  Port 2: 0100 power
  Port 3: 0100 power
Current status for hub 1-1 [0424:2514, USB 2.00, 4 ports, ppps]
  Port 1: 0503 power highspeed enable connect [0424:2514, USB 2.00, 3 ports, ppps]
  Port 2: 0100 power
  Port 3: 0100 power
  Port 4: 0100 power
Current status for hub 1 [1d6b:0002 Linux 4.19.75-v7+ dwc_otg_hcd DWC OTG Controller 3f980000.usb, USB 2.00, 1 ports, ppps]
  Port 1: 0503 power highspeed enable connect [0424:2514, USB 2.00, 4 ports, ppps]
```
Here only the 1-1 will be used as, following https://github.com/mvp/uhubctl#raspberry-pi-3b : 
* Main hub 1-1, all 4 ports ganged, all controlled by port 2 (turns off secondary hub ports as well). Port 1 connects hub 1-1.1 below, ports 2 and 3 are wired outside, port 4 not wired.

* Secondary hub 1-1.1 (daisy-chained to main): 3 ports, port 1 is used for Ethernet+WiFi, and ports 2 and 3 are wired outside.

Here is the real test : with a normal cable (with no tape) you can turn OFF then ON (respectively) the 4 USB ports with these 2 commands (right now, I am not sure that you can turn on/off only one of the 4 ports. for me this is all or nothing, and for the moment, it does work fine for me, as I have only the printer on the USB port): 
```
sudo uhubctl -l 1-1 -p 2 -a 0
sudo uhubctl -l 1-1 -p 2 -a 1
```
_**Now, why it would not work ?**_

Just because this library does also turn off the data communication, but also the USB hub itself (from what I see). So when the printer is connected, detected by octoprint, turning off the USB power does also terminate the communication. NO WAY TO PRINT then...  So I wil lhave to still leave with my tape....

![](https://github.com/DuduNord/CrealityLight/blob/main/For_Wiki/USB-TAPE.png)