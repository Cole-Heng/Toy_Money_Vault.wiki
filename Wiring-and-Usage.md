## Wiring
### 2x16 LCD
| LCD Pin | Arduino Pin | Other                                          |
|---------|-------------|------------------------------------------------|
| VSS     | GND         |                                                |
| VDD     | 5V          |                                                |
| V0      |             | Output of a potentiometer between GND and 5  V |
| RS      | 8           |                                                |
| R/W     | GND         |                                                |
| E       | 9           |                                                |
| DB4     | 4           |                                                |
| DB5     | 5           |                                                |
| DB6     | 6           |                                                |
| DB7     | 7           |                                                |
| LED+    |             | 5V   through a 220ohm resistor                 |
| LED-    | GND         |                                                |

### Servo
| Servo Wire | Arduino Pin |
|------------|-------------|
| Brown      | GND         |
| Red        | 5V          |
| Orange     | 3           |

### Misc.
Connect 4 buttons to 5v on one end and connect the other end of each to GND through a 5.1k-ohm resistor and to Arduino pins 2, 10, 11, and 12.
<br>Connect a piezo buzzer between GND and pin 13.
<br>Connect a tilt switch to 5V on one end, and the other end to GND through a 5.1k-ohm resistor and to Arduino pin A0.