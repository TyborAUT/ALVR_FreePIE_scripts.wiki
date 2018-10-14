## Oculus Go with single PS Move Controller
After you have setup [ALVR](https://github.com/polygraphene/ALVR/wiki/Installation) + [FreePIE](https://github.com/polygraphene/ALVR/wiki/FreePIE-Integration), you have to get [PSMoveService](https://github.com/cboulay/PSMoveService/wiki#initial-setup) and [PSMoveFreepieBridge](https://bitbucket.org/hawkinse/psmovefreepiebridge/src/master/).
Be sure you fully calibrate your PS Move controller before using it in VR!

1. enable Bluetooth & PS Move controller
2. run PSMoveService
3. run PSMoveFreepieBridge (when your controller is detected it lights up)
4. run FreePIE and load & run [go_single_psmove.py](https://github.com/TyborAUT/ALVR_FreePIE_scripts/blob/master/go_single_psmove.py)
5. run ALVR, start server
6. start ALVR in your Oculus Go and connect with your server
7. enjoy a low cost VR solution!  :smile:  :smile:

## Default Mode
Maps move btn to trackpad click.

## Fly Mode
With this mode you can move around in virtual space just as if you have head/body tracking.
Use trackpad of Go Controller, touch up/down to fly forward/backward in controller direction, click center to reset movement.

## Arm Rotation
The script implements a virtual arm model with shoulder, elbow, arm forward rotation and hand.
When this mode is selected, you can rotate your upper arm from 0° (down) to 90° (forward) by holding the move btn of your PS Move controller and rotating it up/down. Additionally your arm is a little bit extended when pointing forward, to be able to reach some positions in games (e.g. Star Wars: Droid Repair Bay).

## Button mapping
* Go Controller (right)
  1. trigger  -> "**trigger**"
  1. trackpad -> "**trackpad**" or
     **fly mode** (touch up/down to fly forward/backward in controller direction,
     click center to reset movement)
  1. back     -> "**application_menu**"

* PS Move Controller (left)
  1. trigger  -> "**trigger**"
  1. square   -> "**application_menu**"
  1. triangle -> "**back**"
  1. cross    -> "**grip**"
  1. circle   -> "**start**"
  1. move btn -> selected mode dependent:
     1. **default mode** -> "trackpad click"
     1. **fly mode** with Go Controller trackpad & direction
     1. **arm rotation** with PS Move Controller up/down rotation
  1. PS btn   -> "**system**"
  1. start
  1. select   -> switch between modes: **fly mode**, **arm rotation**