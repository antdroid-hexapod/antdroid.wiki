<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Hardware-componentes](#hardware-componentes)
  - [3D printable parts](#3d-printable-parts)
    - [Recommendations for printing](#recommendations-for-printing)
  - [Bolts, nuts and washers](#bolts-nuts-and-washers)
  - [Vitamins](#vitamins)
- [Assembly](#assembly)
  - [Servo assembly](#servo-assembly)
  - [Leg assembly](#leg-assembly)
    - [Coxa](#coxa)
    - [Tibia](#tibia)
    - [Full assembly](#full-assembly)
  - [Body assembly](#body-assembly)
    - [Bottom case](#bottom-case)
    - [Upper case](#upper-case)
    - [Legs](#legs)
- [Electronic parts](#electronic-parts)
  - [Arduino](#arduino)
    - [Pin strips](#pin-strips)
    - [Power supply headers](#power-supply-headers)
    - [Schematic](#schematic)
  - [Raspberry Pi](#raspberry-pi)
  - [Accesories](#accesories)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


This section of the wiki is dedicated to the printing and assembling of the physicall parts of the hexapod. It is divided in three sub section and you can acces them from the links below. You should check the guide in the proposed order.

#Hardware-componentes

##3D printable parts

The parts have been ***designed in CATIA  V5r21*** with a ***full parametric design***, witch allows you to easily ***resize and adapt*** the model to your own servos or hardware requirements.

Unfortunately, CATIA is not a free opensource program, so if you want to modify it, you will need a license. We would like to port it to a free software solution but, at the moment, it is not posible.

All the parts have been exported to ***stl format***, so you can easily print them.

### Recommendations for printing

| Part             | Layer Height | Infill | Support  | Number of Pieces | Plastic (g) | Material   |
|------------------|--------------|--------|----------|------------------|-------------|------------|
| [Coxa](https://github.com/pando85/antdroid-hardware/blob/master/stl/pierna/Coxa.stl)             |      0.2     |   40%  |    Yes   |         6        |     189     |     PLA    |
| [Femur](https://github.com/pando85/antdroid-hardware/blob/master/stl/pierna/Femur.stl)            |     0.25     |   40%  |    No    |         6        |      30     | PLA or ABS |
| [Femur simetria](https://github.com/pando85/antdroid-hardware/blob/master/stl/pierna/Femur%20simetria.stl)   |     0.25     |   40%  |    No    |         6        |      30     | PLA or ABS |
| [Separador](https://github.com/pando85/antdroid-hardware/blob/master/stl/pierna/Separador.stl)        |      0.2     |   40%  |    No    |         6        |      9      |     PLA    |
| [Tibia](https://github.com/pando85/antdroid-hardware/blob/master/stl/pierna/Tibia.stl)            |      0.2     |   40%  |    Yes   |         6        |     342     |     PLA    |
| [Tapa servo](https://github.com/pando85/antdroid-hardware/blob/master/stl/996R/Tapa%20servo.stl)       |      0.1     |   50%  |    Yes   |        18        |     128     | PLA or ABS |
| [Base inferior](https://github.com/pando85/antdroid-hardware/blob/master/stl/cuerpo/Base%20inferior.stl)    |      0.2     |   25%  |    No    |         1        |     156     |     PLA    |
| [Base superior](https://github.com/pando85/antdroid-hardware/blob/master/stl/cuerpo/Base%20superior.stl)    |      0.2     |   25%  |    No    |         1        |     158     |     PLA    |
| [Base superior RPI2](https://github.com/pando85/antdroid-hardware/blob/master/stl/cuerpo/Base%20superior%20RPI2.stl)    |      0.2     |   25%  |    No    |         1        |     158     |     PLA    |
| [Separador cuerpo](https://github.com/pando85/antdroid-hardware/blob/master/stl/cuerpo/Separador%20cuerpo.stl) |      0.2     |   40%  |    No    |         2        |      19     |     ABS    |
| [Soporte camara](https://github.com/pando85/antdroid-hardware/blob/master/stl/cuerpo/Soporte%20camara.stl)   |      0.2     |   40%  |    No    |         1        |      20     |     ABS    |



***WARN***: To date, Raspberry Pi(RPi) B+ and RPi 2 have been released. We have designed two different cases for the top frame, one called ***base superior*** and a second one called ***base superior RPi2***. You have to print ***ONLY one*** of the two models depending on the model of RPi you have bought. We suggest you to buy the new model but we support the older one too if ou want to use it.

##Bolts, nuts and washers

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th class="tg-031e">Component</th>
    <th class="tg-031e">Used in</th>
    <th class="tg-031e">Number</th>
    <th class="tg-031e">Type</th>
  </tr>
  <tr>
    <td class="tg-031e">Bolt M2.5x20 cabeza avellanada</td>
    <td class="tg-031e">Separador femur</td>
    <td class="tg-031e">12</td>
    <td class="tg-031e">A</td>
  </tr>
  <tr>
    <td class="tg-031e">Bolt M3x20 hexagonal head</td>
    <td class="tg-031e">Servomotor</td>
    <td class="tg-031e">72</td>
    <td class="tg-031e">B</td>
  </tr>
  <tr>
    <td class="tg-031e">Nut M4 autobloqueante</td>
    <td class="tg-031e">Tapa modificada</td>
    <td class="tg-031e">18</td>
    <td class="tg-031e">C</td>
  </tr>
  <tr>
    <td class="tg-031e">Bolt 2.2x6.5 autorroscante</td>
    <td class="tg-031e">Horn/Arduino/RPi</td>
    <td class="tg-031e">80</td>
    <td class="tg-031e">D</td>
  </tr>
  <tr>
    <td class="tg-031e">Bolt M4x16 hexagonal head</td>
    <td class="tg-031e">Tapa modificada</td>
    <td class="tg-031e">18</td>
    <td class="tg-031e">E</td>
  </tr>
  <tr>
    <td class="tg-031e">Nut M3 autobloqueante</td>
    <td class="tg-031e">Pi</td>
    <td class="tg-031e">6</td>
    <td class="tg-031e">F</td>
  </tr>
  <tr>
    <td class="tg-031e">Washer M4</td>
    <td class="tg-031e">Tapa modificada</td>
    <td class="tg-031e">36</td>
    <td class="tg-031e">G</td>
  </tr>
  <tr>
    <td class="tg-031e">Bearing 4x10x4</td>
    <td class="tg-031e">Femur</td>
    <td class="tg-031e">12</td>
    <td class="tg-031e">H</td>
  </tr>
</table>

##Vitamins

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;margin:0px auto;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th class="tg-031e">Component</th>
    <th class="tg-031e">Picture</th>
    <th class="tg-031e">Number</th>
  </tr>
  <tr>
    <td class="tg-031e">Towerpro MG996R 12kg Servo</td>
    <td class="tg-031e"><img src="https://github.com/antdroid-hexapod/antdroid/wiki/images/vitamins/towerpro.JPG" alt="Towerpro MG996R 12kg Servo"  height="75"></a></td>
    <td class="tg-031e">18</td>
  </tr>
  <tr>
    <td class="tg-031e">Rubber End Cap D10mm</td>
    <td class="tg-031e"><img src="https://github.com/antdroid-hexapod/antdroid/wiki/images/vitamins/end-cap.jpg" alt="Rubber end cap "  height="75"></a></td>
    <td class="tg-031e">6</td>
  </tr>
  <tr>
    <td class="tg-031e">Lipo Battery (2S or above)</td>
    <td class="tg-031e"><img src="https://github.com/antdroid-hexapod/antdroid/wiki/images/vitamins/lipo.jpg" alt="Lipo Battery"  height="75"></a></td>
    <td class="tg-031e">1</td>
  </tr>
  <tr>
    <td class="tg-031e">XT60 Connector (Male)</td>
    <td class="tg-031e"><img src="https://github.com/antdroid-hexapod/antdroid/wiki/images/vitamins/conector-xt60.jpg" alt="XT60 Connector"  height="75"></a></td>
    <td class="tg-031e">1</td>
  </tr>
  <tr>
    <td class="tg-031e">YEP 20A SBEC</td>
    <td class="tg-031e"><img src="https://github.com/antdroid-hexapod/antdroid/wiki/images/vitamins/SBEC-5.png" alt="YEP 20A SBEC"  height="75"></a></td>
    <td class="tg-031e">1</td>
  </tr>
  <tr>
    <td class="tg-031e">Arduino Mega 2560 r3</td>
    <td class="tg-031e"><img src="https://github.com/antdroid-hexapod/antdroid/wiki/images/vitamins/Arduino-meg-iso.jpg" alt="Arduino Mega 2560 r3"  height="75"></a></td>
    <td class="tg-031e">1</td>
  </tr>
  <tr>
    <td class="tg-031e">Arduino Mega Proto Shield R3</td>
    <td class="tg-031e"><img src="https://github.com/antdroid-hexapod/antdroid/wiki/images/vitamins/prot-arduino-mega-v3.jpg" alt="Arduino Mega Proto Shield R3"  height="75"></a></td>
    <td class="tg-031e">1</td>
  </tr>
  <tr>
    <td class="tg-031e">Male Pin Strip 0.1''</td>
    <td class="tg-031e"><img src="https://github.com/antdroid-hexapod/antdroid/wiki/images/vitamins/entrada-triterminal.JPG" alt="Male Pin Strip 0.1"  height="75"></a></td>
    <td class="tg-031e">60</td>
  </tr>
  <tr>
    <td class="tg-031e">DC 7V-24V To DC 5V 3A USB</td>
    <td class="tg-031e"><img src="https://github.com/antdroid-hexapod/antdroid/wiki/images/vitamins/convertidor-USB-3.png" alt="DC 7V-24V To DC 5V 3A USB"  height="75"></a></td>
    <td class="tg-031e">1</td>
  </tr>
  <tr>
    <td class="tg-031e">RPi B/B+ or 2</td>
    <td class="tg-031e"><img src="https://github.com/antdroid-hexapod/antdroid/wiki/images/vitamins/raspiB.jpg" alt="RPi B/B+ or 2 "  height="75"></a></td>
    <td class="tg-031e">1</td>
  </tr>
  <tr>
    <td class="tg-031e">8GB SD Card</td>
    <td class="tg-031e"><img src="https://github.com/antdroid-hexapod/antdroid/wiki/images/vitamins/8GBSD.jpg" alt="8GB SD Card"  height="75"></a></td>
    <td class="tg-031e">1</td>
  </tr>
  <tr>
    <td class="tg-031e">USB Wifi</td>
    <td class="tg-031e"><img src="https://github.com/antdroid-hexapod/antdroid/wiki/images/vitamins/wifi-dongle.jpg" alt="USB Wifi"  height="75"></a></td>
    <td class="tg-031e">1</td>
  </tr>
</table>

***WARN***: To date, Raspberry Pi(RPi) B+ and RPi 2 have been released. We have designed two different cases for the top frame, one called ***base superior*** and a second one called ***base superior RPi2***. You have to print ***ONLY one*** of the two models depending on the model of RPi you have bought. We suggest you to buy the new model but we support the older one too if ou want to use it.


Optional

</style>
<table class="tg">
  <tr>
    <th class="tg-031e">Component</th>
    <th class="tg-031e">Picture</th>
    <th class="tg-031e">Number</th>
  </tr>
  <tr>
    <td class="tg-031e">Raspberry Pi Camera Board</td>
    <td class="tg-031e"><img src="https://github.com/antdroid-hexapod/antdroid/wiki/images/vitamins/raspberry-camara-2.jpg" alt="Camera Board"  height="75"></a></td>
    <td class="tg-031e">1</td>
  </tr>
  <tr>
    <td class="tg-031e">LiPo low voltage alarm</td>
    <td class="tg-031e"><img src="https://github.com/antdroid-hexapod/antdroid/wiki/images/vitamins/batt-monitor-3S.jpg" alt="LiPo low voltage alarm" height="75"></td>
    <td class="tg-031e">1</td>
  </tr>
  <tr>
    <td class="tg-031e">PS3 Dualshock controller</td>
    <td class="tg-031e"><img src="https://github.com/antdroid-hexapod/antdroid/wiki/images/vitamins/ps3stock.png" alt="PS3 Dualshock controller" height="75"></td>
    <td class="tg-031e">1</td>
  </tr>
  <tr>
    <td class="tg-031e">USB Bluetooth</td>
    <td class="tg-031e"><img src="https://github.com/antdroid-hexapod/antdroid/wiki/images/vitamins/bluetooth.jpg" alt="USB Bluetooth" height="75"></td>
    <td class="tg-031e">1</td>
  </tr>
</table>

***WARN***: The SBEC doesn't alert of a low battery charge. It is highly recommendable to add a voltage alarm to the LiPo battery in order to not damage it.

The Raspberry Pi B has only two USB ports. One of them is going to be used by the serial connection with the Arduino MEGA. This fact leaves us two connectivity options:

  1. Bluetooth
  2. Wifi

If you want to use them at the same time you will have to buy a USB hub with external power supply because the RPi can not power several devices with a high power consumption.

#Assembly

##Servo assembly

In order to increase the stability of the structure, we are going to modify our MG 996 servos turning the old bottom case into a new one. This modification adds a new plastic shaft in the bottom of the servo. This step must be done before we introduce the motor in its corresponding hole in order to make easier the assembly. The first step is to remove the old bottom case. 

1. Remove the four long screws of the servo. You should be able to remove smoothly the bottom case. We are not going to use the old case so you can keep it or you can trow it to the trash.

2. Insert the new case in his place and thight the screws.
![Servo AntDroid](https://github.com/antdroid-hexapod/antdroid/wiki/images/assembly/servo/servo3.png)

3. Glue the head of [E type](https://github.com/antdroid-hexapod/antdroid/wiki/Assembly-guide#bolts-nuts-and-washers) screw in the hexagonal groove.

4. The final step is to set in the circular horn in its place. Put pressure on the horn until it reaches the top of the servo's axe and tight the bolt of the horn.
![Servo horn AntDroid](https://github.com/antdroid-hexapod/antdroid/wiki/images/assembly/servo/servo2.png)

If you are going to do this step with all the servos at the same time, you should now that is better to only mount six horns. We are going to set in the rest of them while assembling the leg.

##Leg assembly

### Coxa

**Servo coxa**

Insert one of the custom servos in the hollow of the coxa. Be aware of the orientation of the servo. You can check it by looking at the groove that the coxa has to make easier the insertion of the servo's wire. This servo is one of the six in which you should have set in the horn.

![Coxa servo assembly AntDroid](https://github.com/antdroid-hexapod/antdroid/wiki/images/assembly/leg/pata1.png)

The space for the servo is quite small so be carefull to not broke the plastic or the servo putting to much pressure. You can file the inner hollow to do easier the insertion. 

Once you finished, tight the four [B type](https://github.com/antdroid-hexapod/antdroid/wiki/Assembly-guide#bolts-nuts-and-washers) bolts with the allen key. 

**Servo coxa 2**

Insert another servo in the other hollow. This servo shouldn't have the horn assembled. As we did before, tigth four [B type](https://github.com/antdroid-hexapod/antdroid/wiki/Assembly-guide#bolts-nuts-and-washers) bolts. Three coxas should have the servo pointing in one direction and the other three opposite them.

![Servo coxa 2 Antdroid assembly](https://github.com/antdroid-hexapod/antdroid/wiki/images/assembly/leg/pata2.png)

We have finished with the coxa. You can leave it apart for the moment.

###Tibia

**Servo**

Insert one servo in the hollow of the tibia. Tight 4 [B type](https://github.com/antdroid-hexapod/antdroid/wiki/Assembly-guide#bolts-nuts-and-washers) bolts and remember to not assemble the horn. As it happened with the coxas, three servos should be pointing one direction and the other ones should be assembled opposite them.

![Tibia servo assembly](https://github.com/antdroid-hexapod/antdroid/wiki/images/assembly/leg/pata3.png)

**Foot**
Remember to add the rubber end cup to the end of the leg.

###Full assembly

**Femur**

Put pressure on the 4x8x4 bearing to introduce it into the hole of the femur. Put one femur in its correct place as indicated below. Set in the horn and tight it with the provided screw. Tight the two or four (as you wish) [D type](https://github.com/antdroid-hexapod/antdroid/wiki/Assembly-guide#bolts-nuts-and-washers) bolts in the horn to join the femur with the horn.

![femur assembly Antdroid](https://github.com/antdroid-hexapod/antdroid/wiki/images/assembly/leg/pata5.png)

Use two [G type](https://github.com/antdroid-hexapod/antdroid/wiki/Assembly-guide#bolts-nuts-and-washers) washers to ensure the union between the femur and the tibia. Put one in one side if the femur and other in the other side. Tight the four pieces with a [F type](https://github.com/antdroid-hexapod/antdroid/wiki/Assembly-guide#bolts-nuts-and-washers) nut.

The orientation of the servos is extremely important in order to not damage the servomotos in the first boot of the robot. If the central positions of the servos are to away from the desired point, the leg can collide with itself.

![Legs assembly 3](https://github.com/antdroid-hexapod/antdroid/wiki/images/assembly/body/calibracion1.jpg)

**Femur and separator**

Join the separator with one [A type](https://github.com/antdroid-hexapod/antdroid/wiki/Assembly-guide#bolts-nuts-and-washers) bolt to the femur you assembled in the last step and put to other femur in its place as seen below. We recommend you to brush up the holes of the separators with a 2.5 drill.

![Femur assembly Antdroid 2](https://github.com/antdroid-hexapod/antdroid/wiki/images/assembly/leg/pata6.png)

Put pressure on the 4x8x4 bearing to introduce it into the hole of the femur. Join the femur with the horn with two or four [D type](https://github.com/antdroid-hexapod/antdroid/wiki/Assembly-guide#bolts-nuts-and-washers) bolts and tight the screw of the horn to the servo's axe. Use one [A type](https://github.com/antdroid-hexapod/antdroid/wiki/Assembly-guide#bolts-nuts-and-washers) bolt to join the separator with the other side of the femur. 

Use two [G type](https://github.com/antdroid-hexapod/antdroid/wiki/Assembly-guide#bolts-nuts-and-washers) washers to ensure the union between the femur and the tibia. Put one in one side if the femur and other in the other side. Tight the four pieces with a [F type](https://github.com/antdroid-hexapod/antdroid/wiki/Assembly-guide#bolts-nuts-and-washers) nut.

##Body assembly


###Bottom case

**Separators and Arduino**

Insert the two body separators in their respective holes. It is highly recommended to sand de top and the bottom of the pieces if you have to do to much pressure to put them together . Tight six [D type](https://github.com/antdroid-hexapod/antdroid/wiki/Assembly-guide#bolts-nuts-and-washers) bolts. 

![Upper case](https://github.com/antdroid-hexapod/antdroid/wiki/images/assembly/body/cuerpo1.png)

**Protoshield**

Join the protoshield with the Arduino. This step should be completed when you have finish the wiring of the protoshield. For more information go to [this link](https://github.com/pando85/antdroid/wiki/Arduino).

![protoshield](https://github.com/antdroid-hexapod/antdroid/wiki/images/assembly/body/cuerpo2.png)


### Upper case

Tight two [D type](https://github.com/antdroid-hexapod/antdroid/wiki/Assembly-guide#bolts-nuts-and-washers) bolts. The Raspberry Pi's USB should be facing the same side that the Arduino's USB.

![Raspberry assembly](https://github.com/antdroid-hexapod/antdroid/wiki/images/assembly/body/cuerpo3.png)

###Legs

**Legs**

Join one leg with the upper body setting the horn of the servo in the groove that the case has for it. Tight two [D type](https://github.com/antdroid-hexapod/antdroid/wiki/Assembly-guide#bolts-nuts-and-washers) bolts for each leg you attach.

![Legs assembly](https://github.com/antdroid-hexapod/antdroid/wiki/images/assembly/body/cuerpo4.png)

The orientation of the servos is extremely important in order to not damage the servomotos in the first boot of the robot. If the central positions of the servos are to away from the desired point, the leg can collide with the body.

![Legs assembly 2](https://github.com/antdroid-hexapod/antdroid/wiki/images/assembly/body/calibracion2.jpg)

**Bottom case**

Assembly the bottom case to the body. Insert the plastic axes in the holes that the case has for them. As we mention before, tight one [E type](https://github.com/antdroid-hexapod/antdroid/wiki/Assembly-guide#bolts-nuts-and-washers) bolt in the hole of the axe to increase its resistance. Use a [G type](https://github.com/antdroid-hexapod/antdroid/wiki/Bolts,-nuts-and-washers) washer.

![full assembly](https://github.com/antdroid-hexapod/antdroid/wiki/images/assembly/body/cuerpo5.png)

The battery can be allocated on the upper case.

![battery](https://github.com/antdroid-hexapod/antdroid/wiki/images/assembly/body/cuerpo7.png)


#Electronic parts

The electronic system is made up of the following components

- LiPo battery
- DC/DC converters
  - SBEC
  - USB converter
- LiPo alarm

The next schematic shows a general overview of the electrical system of the Antdroid:

![](https://github.com/antdroid-hexapod/antdroid/wiki/images/electricalsystem/esquema-alimentacion.png)

A USB hub was involved in the first assembly in order to allow us to connect the WIFI and the BT dongles (one of the Raspberry Pi's USB ports is used by the Arduino). The RPi2 and the RPi B+, which have 4 USB ports instead of 2, fixed that problem. Nevertheles, the robot can be operated using just the WIFI connection.

##LiPo battery

Minimum requirements:
- 1x 3 cell battery
- Current rating of at least 10 A.

##LiPo alarm

There are two ways to plug the alarm in, which are shown below:
![](https://github.com/antdroid-hexapod/antdroid/wiki/images/electricalsystem/esquematico-alarma.png)

Due to its simplicity, we recommend the first wiring. 

##Arduino
The Arduino MEGA has a protoshield which makes easier connecting the servos to the microcontroller. The protoshield integrates 18 triterminal connectors welded directly to the PCB, one for each servomotor. The Arduino MEGA has a A-B USB wire wich connects the microcontroler with the Raspberry Pi.


![](https://github.com/antdroid-hexapod/antdroid/wiki/images/vitamins/entrada-triterminal.JPG)

The shield has a negative and a positive track to power all the servomotors. So, one of the pins of the triterminal connector has to be welded to the negative, a second one to the positive and the last pin has to be connected to one of the digital pin outputs of the Arduino. Usually, the red wire of the servo has to be connected to the positive, the brown wire to the negative and the orange wire is for the signal, so be carefull while welding the power tracks to the triterminal pins. A wrong connection may destroy your servomotors.

![](https://github.com/antdroid-hexapod/antdroid/wiki/images/electricalsystem/Arduino-protoboard-bb.png)

The protoshield and the servos are powered by the 20A SBEC. It is highly recommendable to unify the ground of the SBEC with the ground of the Arduino. The MG996R works fine with a 6v input, so the SBEC can be set to this voltage thanks to its jumper.

![](https://github.com/antdroid-hexapod/antdroid/wiki/images/electricalsystem/Servomotores.png)

