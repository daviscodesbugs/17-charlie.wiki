# Configuration File

The `gamestate_integration.cfg` file is loaded on game launch and tells CS:GO what kind of information to gather about the current game state and where to send that information.

## Settings

`uri` The address which the game will be sending game state data to.

`timeout` The amount of time the game will wait until deciding a data send has failed.  
The game will only try to make one request at a time, so the lower this value, the more responsive the data will seem.

`buffer` The amount of time to capture data to send.  
Smaller values will cause more frequent sends with less data.

`throttle` The max
`heartbeat` 