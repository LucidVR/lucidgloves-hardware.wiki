These are the addresses in "EEPROM" that are used for different functions in LucidGloves firmware.  
_Note: The ESP32 doesn't actually have EEPROM, so the EEPROM library emulates it's existence using the onboard flash. The addresses here will not directly reflect the addresses in that flash storage._


| Address | Description                                             |
|---------|---------------------------------------------------------|
| 0x00.0     | Calibration state of gloves (0 or 1)                    |
| 0x00.1     | Intermediate calibration status (0 or 1)                |
| 0x00.2 - 0x00.7 | Reserved                                             |
| 0x01 - 0x04   | Max travel of thumb (4-byte integer)                    |
| 0x05 - 0x08   | Max travel of index finger (4-byte integer)             |
| 0x09 - 0x0C  | Max travel of middle finger (4-byte integer)            |
| 0x0D - 0x10 | Max travel of ring finger (4-byte integer)              |
| 0x11 - 0x14 | Max travel of pinky finger (4-byte integer)             |
| 0x15 - 0x18 | Intermediate value 1 for thumb (4-byte integer)         |
| 0x19 - 0x1C | Intermediate value 2 for thumb (4-byte integer)         |
| 0x1D - 0x20 | Intermediate value 1 for index finger (4-byte integer)  |
| 0x21 - 0x24 | Intermediate value 2 for index finger (4-byte integer)  |
| 0x25 - 0x28 | Intermediate value 1 for middle finger (4-byte integer) |
| 0x29 - 0x2C | Intermediate value 2 for middle finger (4-byte integer) |
| 0x2D - 0x30 | Intermediate value 1 for ring finger (4-byte integer)   |
| 0x31 - 0x34 | Intermediate value 2 for ring finger (4-byte integer)   |
| 0x35 - 0x38 | Intermediate value 1 for pinky finger (4-byte integer)  |
| 0x39 - 0x3C | Intermediate value 2 for pinky finger (4-byte integer)  |