#Gaits

[Setup](https://github.com/pando85/antdroid/wiki/Setup-guide) > [AntDroid package](https://github.com/pando85/antdroid/wiki/Setup-guide#2-antdroid-package) > [Custom gait](https://github.com/pando85/antdroid/wiki/Custom-gait)

## Change gait
To change gait you need to send Gait message.

Gait message form:
```Args [Type, leg0, leg1, leg2, leg3, leg4, leg5]```

Where type is defined like this table:

|        | Type | Sequence           |
|--------|------|--------------------|
| Custom | 0    | What you want!     |
| Tripod | 1    | {0, 1, 1, 0, 0, 1} |
| Ripple | 2    | {0, 2, 3, 1, 2, 0} |

**Note:** by default Tripod is enabled.

Sequence is only for custom type.

## Sequence explanation
Sequence is a vector that coincide it member with leg and its vaule means the turn in which the leg is going to move.

For example tripod gait with sequence: *{0, 1, 1, 0, 0, 1}*

| Leg | Turn to move |
|-----|--------------|
| 0   | 0            |
| 1   | 1            |
| 2   | 1            |
| 3   | 0            |
| 4   | 0            |
| 5   | 1            |

So, first move is *legs{0,3,4}* and second move involves *legs{1,2,5}*

---------------------

See also:

|[1. Antdroid package](https://github.com/pando85/antdroid/wiki/Installing-Antdroid-package)|[2. Hexapod calibration](https://github.com/pando85/antdroid/wiki/Hexapod-calibration)|[3. Autostart AntDroid processes](https://github.com/pando85/antdroid/wiki/Autostart-AntDroid-processes)|
|-----|--------|------------|