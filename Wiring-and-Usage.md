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

## Usage
On startup, you will be asked to create a 4-digit passcode. Once the code is entered with the buttons, the servo will turn and lock the vault. To unlock the vault, re-enter the password. If the wrong password is entered, the lock will not open. Once the vault is unlocked, the door can be opened, and pushing any button will lock it again. If the safe is in a locked state it is picked up or moved enough to trigger the tilt switch, an alarm will sound and will not stop until the correct password is entered.