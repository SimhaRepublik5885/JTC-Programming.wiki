Simple LED traffic light program written using Python for **Raspberry Pi 4 Model B**.

```python
from gpiozero import LED
from gpiozero import PWMLED
# from signal import pause
import time

red_ledpin = LED (19) # GPIO PIN 19
yellow_ledpin = LED (20) # GPIO PIN 20
green_ledpin = PWMLED (21) # GPIO PIN 21

while True:
# red signal:
	red_ledpin.on() # Turn LED ON
	time.sleep(8.0) # Turn LED OFF after 8 seconds
	red_ledpin.off() # Turn LED OFF

# green signal:
	green_ledpin.on()
	time.sleep(8.0)
	green_ledpin.off()

# green signal (blink 1):
	time.sleep(1.0)
	green_ledpin.on()
	time.sleep(1.0)
	green_ledpin.off()
# green signal (blink 2):		
	time.sleep(1.0)
	green_ledpin.on()
	time.sleep(1.0)
	green_ledpin.off()

# green signal (pulse):		
#	time.sleep(1.0)
#	green_ledpin.pulse()
#	time.sleep(4.0)
#	green_ledpin.off()
	
# yellow signal:
	yellow_ledpin.on()
	time.sleep(4.0)
	yellow_ledpin.off()
```
Red >> Green >> Yellow >> Red\
Green = blink twice or pulsate