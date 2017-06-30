### **What’s about duplicate or mirror mode?**

By using duplicate/mirror mode you are able to print se same gcode at the same time twice.

As user there are some concepts that can be taken into account when we are going to use duplicate/mirror mode. The most important is to know what is the Z offset of the printer because when you are printing with duplicate mode the height bed is the same for each nozzle.

 
### **What can happen if the Z offset is high?**

For a given Z offset what can happen is that the first layer wouldn’t be well adhered with the bed. This offset can be negative or positive, meaning that the right nozzle is higher or lower than left nozzle, so what we developed this feature with the following approach:

* We consider that a good Z offset is less than 0.05 mm because is height difference between lines in Z calibration

* For a high Z offset(higher than 0.05) we recommend to use raft to compensate this offset


According to use raft, we developed a custom raft according to the offset of the printer. 


### **How is custom raft going to work?**

At first, if the offset is higher than 0.05 mm, the further nozzle is going to start the raft. This hotend is going to repeat the first raft layer until be in the same height as the other hotend.

### **What does it happen if I have an offset higher than 0.05mm?**

The printer is going to work as a raft gcode, taking the first layer as reference to make the compensation. 


### **How do you setup duplicate or mirror mode?**

Nowadays we don’t have ready our Cura software for dual printing but it’s possible to set up the gcode to make it works.

_First step:_

Make sure that you are placing the model into the left of the bed, taking into account that you will divide the printing surface. So half of the bed is for left hotend and the other is for right hotend. 

_Second step:_

Know your Z offset, and decide if you are going to us raft or not. Use M503 to know the calibration values.

_Third step:_

Use at the beginning of the gcode the proper G/M codes to start with the dual mode.


### **How do you activate duplicate or mirror mode?**

There are 2 modes:

* Duplication mode

* Duplication Mirror mode

Actually we don’t release configs for that but the gcode headers have to follow this structure:

Headers e.g. (code commented, important in bold):

`M190 S58`

`M104 S210 T0`

`M190 S58`

`M104 S210 T1`

`M190 S65`

`M109 S210 T0`

`M109 S210 T1`

`G21                               ;metric values`

`G90                               ;absolute positioning`

`M107                              ;start with the fan off`

`G28 X0 Y0                         ;move X/Y to min endstops`

`G28 Z0                            ;move Z to min endstops`

`T0                                ;switch to the 2nd extruder`

`G92 E0                            ;zero the extruded length`

`G1 F141.08 E10.0 ;extrude 10.0mm of feed stock`

`G92 E0                            ;zero the extruded length again`

`G1 F2400 E-4`

`T1                                ;switch to the 1st extruder`

`G92 E0                            ;zero the extruded length`

`G1 F141.08 E10.0 ;extrude 10.0mm of feed stock`

`G92 E0                            ;zero the extruded length again`

`G1 F2400 E-4`

`G91`

`G1 F12000 Z5`

`G90`

`T0`

**`;Select in which mode you will work`**

**`;Note: the X axis should be homed after changing dual x-carriage mode.`**

**`;M605 S3: Default mode`**

**`;M605 S5 [Xnnn] [Rmmm]: Duplication mode. The second extruder will duplicate the first with nnn`**

**`;                         millimeters x-offset and an optional differential hotend temperature of`**

**`;                         mmm degrees. E.g., with "M605 S5 X100 R2" the second extruder will duplicate`**

**`;                         the first with a spacing of 100mm in the x direction and 2 degrees hotter.`**

**`;`**

**`;M605 S6: Duplication Raft Mirror mode`**

**`;`**

**`;Note: the X axis should be homed after changing dual x-carriage mode.`**

`M605 S5 X105	;Set duplication mode	`

`G92 E-4 ;zero the extruded length again`

;Gcode starts below

[Hollow_Draudi_dupli](https://drive.google.com/file/d/0B2_NQ_EdNa7Hdkk2NmtCaGR3QVU/view?usp=sharing)

[Last update 29/06/2017]
