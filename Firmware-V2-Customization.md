This is how to customize the configuration for the firmware to work with different boards, glove configs, etc.

This configuration is stored inside of **lucidgloves-firmware.ino**.

* `DEBUG_LED` - The pin on the board to be used for LED debugging.  
* `COMMUNICATION` - Set this to your preferred communication protocol.  
  - `COMM_SERIAL` - USB Serial Communication  
  - `COMM_BTSERIAL` - Bluetooth Serial Communication (Not finished in driver yet)  
* `LOOP_TIME` - The time to be elapsed between loops, how many ms between data sends  
* `CALIBRATION_LOOPS` - The number of loops that should occur until the glove stops calibrating. Set to -1 to always calibrate.  
* `SERIAL_BAUD_RATE` - The baud rate of the serial communication. Only used if COMMUNICATION == COMM_SERIAL  
* `BTSERIAL_DEVICE_NAME` - The name of the Bluetooth device advertized. Only used if COMMUNICATION == COMM_BTSERIAL  

**Pin Configuration**  
`PIN_PINKY` - The analog pin to be set for the pinky finger potentiometer. Recommended for Nano: `A0`  
`PIN_RING` - The analog pin to be set for the ring finger potentiometer. Recommended for Nano: `A1`  
`PIN_MIDDLE` - The analog pin to be set for the middle finger potentiometer. Recommended for Nano: `A2`  
`PIN_INDEX` - The analog pin to be set for the index finger potentiometer. Recommended for Nano: `A3`  
`PIN_THUMB` - The analog pin to be set for the thumb potentiometer. Recommended for Nano: `A4`  
`PIN_JOY_X` - The analog pin to be set for the joystick x-axis. Recommended for Nano: `A6`  
`PIN_JOY_Y` - The analog pin to be set for the joystick y-axis. Recommended for Nano: `A7`  
`PIN_JOY_BTN` - The GPIO pin to be set for the joystick click. Recommended for Nano: `7`  
`PIN_A_BTN` - The GPIO pin to be set for the A button. Recommended for Nano: `8`  
`PIN_B_BTN` - The GPIO pin to be set for the B button. Recommended for Nano: `9`  
`PIN_TRIG_BTN` - The GPIO pin to be set for a trigger button. *Unused if using gestures.* Recommended for Nano: `10`    
`PIN_GRAB_BTN` - The GPIO pin to be set for a grab button. *Unused if using gestures.* Recommended for Nano: `11`   
`PIN_PNCH_BTN` - The GPIO pin to be set for a pinch button. *Unused if using gestures.* Recommended for Nano: `12`

* `ANALOG_MAX` - The maximum analog value to be used. Depends on the ADC resolution.
  - Use `1023` for Arduino, `4095` for ESP32
* `FLIP_POTS` - Whether or not the finger potentiometer values need to be flipped.

* `TRIGGER_GESTURE` - Whether or not to recognize gestures for the trigger (closing your index finger)  
* `GRAB_GESTURE` - Whether or not to recognize gestures for grab (closing your hand)  
* `PINCH_GESTURE` - Whether or not to recognize gestures for pinch (pinching with thumb and index finger)  

* `JOYSTICK_BLANK` - Set this to true if you don't have a joystick plugged in. Set false if you have a joystick.
* `JOY_FLIP_X` - Flip the x-axis values in the joystick
* `JOY_FLIP_Y` - flip the y-axis values in the joystick

* `NO_THUMB` - If you have no thumb plugged in.