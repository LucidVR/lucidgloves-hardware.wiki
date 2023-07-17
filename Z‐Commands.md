On Firmware v5 and above, sending Z-Commands on alpha encoding will do specific actions.

| Command       | Functionality                                                                                                      |
|---------------|--------------------------------------------------------------------------------------------------------------------|
| ZSaveTravel   | This command saves the maximum travel (range of movement) for each finger.                                         |
| ZSaveInter    | This command saves the intermediate maximum and minimum values for each finger.                                   |
| ZClearData    | This command clears the flags that are set for saved data, effectively resetting the glove to its default state. |