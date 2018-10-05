This script will allow you to use 2 playstation move controllers as your hands and 1 to track the position of your head.
You can use a controller with no magnetometer for your head as orientation is ignored tracking is only done for position.

**Reccomended Setup**
4x PS3EYE Cameras in the corners of your room, all pointing into an overlapping center
2x Version 1 PSmove controllers (ZCM1x) with MiniUSB ports (Magnetometer enabled controllers)
1x Any version PSMove controller (ZMC2x) will work just as well as we wont be using orientation tracking

**Setup**
Follow the PSMoveService guide to setup your equipment [PSMoveService Wiki](https://github.com/cboulay/PSMoveService/wiki)
I reccomend you set the hand and head controller positional filter to passthrough to increase speed (turn it back on if you have tracking issues), you can also set the HMD controller to passthrough on orientation to avoid wasting cpu time on it

**Running**
1. Turn on and pair your controllers
2. Start ALVR - Make sure controller is enabled
3. Start PSMoveService
4. Start PSMoveFreePieBridge
5. Pick 2 for controllers, then 3, then 0,1,2, with n for custom bulb colour
6. Enter -1 for trigger
7. Start Freepie and load up the script, run it
8. First time only:
9. Run room setup, stand in center with helmet on during floor calibration and enter 140cm

Enjoy VR!
