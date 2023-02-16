`FlagManager.ts` tracks placed flags and runs commands based on which exist and the parameters in their names

## Actionable Flags

[] = optional parameters

* internationalDataVisuals [roomName]
  * Displays visuals in the room specified in the roomName parameter, or otherwise in the room the flag is placed in
  * param roomName: which room to try to display the visuals in
* abandonCommune [roomName]
  * Assigns abandon as true in the commune specified in the roomName parameter, or otherwise in the commune the flag is placed in
  * Must be placed in or otherwise specify the roomName of a commune
  * param roomName: which commune to abandon