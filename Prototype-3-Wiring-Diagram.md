In the most recent version of firmware, the order for fingers is as follows: 
(Corresponding from the pin of the Arduino to the center pin of the potentiometer)
- `A0` - Pinky Finger
- `A1` - Ring Finger
- `A2` - Middle Finger
- `A3` - Pointer Finger
- `A4` - Thumb (Optional)
- `A6` - Joystick X Axis (Optional)
- `A7` - Joystick Y Axis (Optional)
- `D7` - Joystick Click (Optional)
- `D8` - Button 1 (Optional)
- `D9` - Button 2 (Optional)

The buttons are in pullup configuration.
If you need different pin numbers, no problem, just change them in the firmware.

This diagram shows how to wire the potentiometers. (The breadboard is just for demonstration)
![Wiring Diagram](https://cdn.discordapp.com/attachments/784833028379770930/821538168984698880/unknown.png)