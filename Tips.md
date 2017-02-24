**#1** M-Codes: _**M510**_ and _**M520**_ are useful to change the temperature configuration for each hotend

**I**: insert filament temperature
**R**: remove filament temperature
**B**: bed temperature
**P**: printing temperature
* M510: Change temperatures of the left hotend 
* M520: Change temperatures of the right hotend 

Format example: _**M510 I210 R170 B70 P210.**_

**#2** M-Code: _**M530**_ is useful to change the calibration values

* **X**: X offset       <-----XR

* **Y**: Y offset       <-----YR

* **Z**: Z offset       <-----ZR

* **P**: z-prove offset <-----ZL


Format example: _**M530 X303.9 Y0.25 Z0.30 P-2.35.**_

Also if we want to change a single value:

Format example: _**M530 P-2.35.**_

**#3** M-Code: _**M503**_ show us the configuration values

Example:

echo:Steps per unit:

echo:  M92 X80.00 Y80.00 Z1600.00 E152.00

echo:Maximum feedrates (mm/s):

echo:  M203 X250.00 Y180.00 Z15.00 E60.00

echo:Maximum Acceleration (mm/s2):

echo:  M201 X2250 Y2250 Z80 E800

echo:Acceleration: S=acceleration, T=retract acceleration

echo:  M204 S1500.00 T2000.00

echo:Advanced variables: S=Min feedrate (mm/s), T=Min travel feedrate (mm/s), B=minimum segment time (ms), X=maximum XY jerk (mm/s),  Z=maximum Z jerk (mm/s),  E=maximum E jerk (mm/s)

echo:  M205 S0.00 T0.00 B20000 X5.00 Z0.40 E5.00

echo:Home offset (mm):

echo:  M206 X0.00 Y0.00 Z0.00

echo:PID settings:

echo: M301 LEFT P15.16 I1.16 D49.38 - M301 RIGHT P15.16 I1.16 D49.38

echo:Offsets (mm):

echo: X 303.70 Y -0.15 Z 0.10 Z probe-2.85

echo:Temp (ï¿½C):

echo: L_INSERT 220.00 L_REMOVE 170.00 L_BED 65.00 L_PRINT 215.00

echo:Temp (ï¿½C):

echo: R_INSERT 220.00 R_REMOVE 170.00 R_BED 65.00 R_PRINT 215.00

echo:LOG:

echo: prints 4.00 hours print 15.00 prints finished 4.00 max temp L 216.00 max temp R 198.00 max temp B 50.00

**#4** Bed Calibration Offsets procedure

Two offsets calibration have been implemented to set a correction to the screw left and right.

**Procedure:**

Once you finish the Bed Calibration, you have to print the Bed Calibration Mesh pattern. If your print results in a successful flat bed, you don't need to apply an offset. If not, you must adjust manually the screws until you get a successful flat bed.                                                            

