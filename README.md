# ArduinoSpyDoor
Automated entryway for a secretive spy organization, built on an Arduino.

## How it works
- **Open/closed switch:** a potentiometer sets whether the agency is open. When it's turned to "closed", the door ignores all input and the Serial monitor shows "Agency Closed".
- **Arrival:** pressing the hidden button shows "Welcome! Enter your pin!" on the Serial monitor.
- **Access codes:** the person enters a code on the 4×4 keypad and presses `#`. There are three roles: Spy, Analyst and Director. `*` clears the entry, and entries longer than 6 digits are rejected.
- **Door:** a correct code turns the servo to open the door. A photoresistor detects the person walking through and closes the door behind them.
- **Intruder alert:** every second incorrect attempt sounds a buzzer inside HQ.
- **Logging:** after each attempt, the number of entries per role and the number of incorrect attempts are printed to the Serial monitor.

## Hardware
| Part | Pin |
|---|---|
| 4×4 matrix keypad | rows 9, 8, 7, 6 · columns 5, 4, 3, 2 |
| Servo (door) | 11 |
| Hidden button | 10 |
| Buzzer | 12 |
| Photoresistor | A0 |
| Potentiometer (open/closed) | A1 |

## Build
Open `SPyDoor.ino` in the Arduino IDE, install the **Keypad** library (Library Manager), select your board and upload. Open the Serial monitor at 9600 baud.

> The access codes are hardcoded for this demo. A real system would store them hashed in EEPROM and lock out after repeated failures.
