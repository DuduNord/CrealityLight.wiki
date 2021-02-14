### TurnOff service : 
https://www.instructables.com/Simple-Raspberry-Pi-Shutdown-Button/ with :
```import RPi.GPIO as GPIO
import os

gpio_pin_number=21
GPIO.setmode(GPIO.BCM)
GPIO.setup(gpio_pin_number, GPIO.IN, pull_up_down=GPIO.PUD_DOWN)
try:
    GPIO.wait_for_edge(gpio_pin_number, GPIO.RISING)
    os.system("sudo shutdown -h now")
except:
    pass
GPIO.cleanup()```
Note : the cleanup command may make some strange things when the RPI does turn of, like restarting LEDs or relay