**#1** M-Codes: M510 and M520 are useful to change the temperature configuration for each hotend

**I**: insert filament temperature
**R**: remove filament temperature
**B**: bed temperature
**P**: printing temperature
* M510: Change temperatures of the left hotend 
* M520: Change temperatures of the right hotend 

Format example: _**M510 I210 R170 B70 P210.**_

**#2** M-Code: M530 is useful to change the calibration values

* **X**: X offset       <-----XR

* **Y**: Y offset       <-----YR

* **Z**: Z offset       <-----ZR

* **P**: z-prove offset <-----ZL


Format example: _**M530 X303.9 Y0.25 Z0.30 P-2.35.**_

Also if we want to change a single value:

Format example: _**M530 P-2.35.**_

**#3** M-Code: M503 show us the configuration values


