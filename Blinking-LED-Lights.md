2 simple options to blink LED lights non-stop using Python...

**Option 1:**
```python
from gpiozero import LED
from gpiozero import PWMLED
from signal import pause
import time

lights_ledpin = PWMLED (19) # GPIO PIN 19

lights_ledpin.pulse() # Just blinking non-stop

pause()
```
**Option 2:**
```python
from gpiozero import LED
from gpiozero import PWMLED
from signal import pause
import time

red_ledpin = PWMLED (19) # GPIO PIN 19
yellow_ledpin = PWMLED (20) # GPIO PIN 20
green_ledpin = PWMLED (21) # GPIO PIN 21

red_ledpin.pulse() # Just blinking red non-stop
yellow_ledpin.pulse() # Just blinking yellow non-stop
green_ledpin.pulse() # Just blinking green non-stop

pause()
```