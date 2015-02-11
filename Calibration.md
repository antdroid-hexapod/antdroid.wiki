#Calibration
In this page you will learn how to do your first calibration, the different options that the calibration menu has and how you can re-calibrate your hexapod if you have to. Moreover, the first calibration is extremely important because if you don't complete it, you won't be able to operate your hexapod.


##1. Default position
If you start your hexapod without calibration process completed, hexapod will write default values to servo calibration positions.

|        | Left | Right  |
|--------|------|-----|
| Coxa    | 90º    | 90º   |
| Femur | 130º    | 50º   |
| Tibia  | 90º    | 90º |

And it will move servos to that position so you can see the error. The position of the servos depends on the position you put them when you assembled the hexapod. 

##2. Starting calibration
To start a calibration just start Antdroid and it will go to default calibration position.

After that you must change the angles that you desire sending a Calibrate message:
```Args [Leg, member, angle]```

|        | From | To  |
|--------|------|-----|
| Leg    | 0    | 5   |
| Member | 0    | 2   |
| Angle  | 0    | 180 |


**Example:**
```bash
$ rostopic pub /Calibrate antdroid_msgs/Calibrate 0 2 90 
```
It will calibrate to 90 degree, tibia of leg 0.

## Completed calibration
If your servors are all in your desired neutral position just send a Calibrate message with angle = 255:

```bash
$ rostopic pub /Calibrate antdroid_msgs/Calibrate 0 2 255
```

Your calibration will be successfully completed and now you will be able to run your hexapod.

##3. Current Calibration

To see your current calibration stored in EEPROM you must send a Calibrate message with angle = 254:
```bash
$ rostopic pub /Calibrate antdroid_msgs/Calibrate 3 1 254
```
And your calibration will be listed.

##4. Move servos while calibrating

By default, when you start the ***calibration mode after the first calibration***, the hexapod will be in ***walk position***. That means that the angles are not the calibration ones. If you want to see the ***real angles***, you have to sen a ***Calibrate message with [angle = 253]***.

```bash
$ rostopic pub /Calibrate antdroid_msgs/Calibrate 0 0 253
```
The hexapod's servos will go to the calibration angles. If you don't turn off this mode, every time you send a new Calibration message the corresponding servo will go to the desired location.

If you **don't want to move the servo** when you calibrate it, you can turn off this mode sending a ***Calibration message with [angle = 252]***.

```bash
$ rostopic pub /Calibrate antdroid_msgs/Calibrate 0 0 252
```