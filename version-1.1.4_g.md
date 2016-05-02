Changes of the version `1.1.5RC`:

**#1** [Bug] during purge : users were able to crash the printer when clicking fast enough in the purge buttons.

**#2** [Enhancement] Thermal Runaway Protection: Enabled the machine protection system in case of termistor failure, so the printer does not burn itself. In case of TRP activation, the printer will shut down all hotends and motors so it will stop printing and screen will blink. More details: TRP is always running when we set a target temperature so if hotends does not reach this temperature with an hyteresis and time period, printer will stop as we explained before. After TRP activation, printer must be rebooted. [#50](../../issues/50) / [aaa55e4](https://github.com/BCN3D/BCN3DSigma-Firmware/commit/aaa55e413260d862f54a17a3982f6e3b10551439)

**#3** [Bug] Adjust filament purge: Similar problem like #1 when we did spam on purge button

**#4** [Bug] Stop Print: System crashed sometimes when we stop the print.

**#5** [Bug] Print Settings Button: System crashed often when we change the window and in the same time printer request the data settings values. In those cases, printer could be busy while pressing the button. Now, Printer waits until printer is not busy.

**#6** [Enhancement] New processing window after stop print: That's a preventive window to make sure that we don't do other operations during the process of stopping the print.

**#7** [Enhancement] Reduction of Insert/Remove filament times: Now, the printer starts to heat up just when we press INSERT/REMOVE button. That way, the hotend is at temperature when the printer finishes all the required movements.

**#8** [Enhancement] Keep the printer heated after doing any filament conditioning: Now, the printer keeps heating the hotends after doing some Purge, Insert or Remove Filament. If you want to cool down the printer, go to cooldown option under temperature menu.

**#9** [Enhancement] Deleted the Insert first window confirmation: Deleted to make the process faster.

**#10** [Bug] Problems on Pause/Resume Print: Added the processing window during pause routine to make sure that we don't execute another Gcode. After Resume, it is not necessary.

**#11** [Bug] Adjust filament purge and accept: When we pressed at the same time purge and accept,  the machine crashed because we execute 2 Gcodes at the same time. Now, when we press purge we can not do accept while extruder is purging and when we press accept show us a progress window.

**#12** [Enhancement] Some speeds movements adjusted: Some speeds movements have been adjusted to make less noisy and quicker XYZ movements.

**#13** [Enhancement] Some movements have been deleted or changed: Unnecessay or incoherent movements have been fixed. In upcomimg updates, more will be improved.

**#14** [Enhancement] New G-Codes: M510 and M520. Command is case sensitive!

**I**: insert filament temperature
**R**: remove filament temperature
**B**: bed temperature
**P**: printing temperature

* M510: Change temperatures of the left hotend 
* M520: Change temperatures of the right hotend 

Format example: _**M510 I210 R170 B70 P210.**_

**#15** [Bug] M505 command changes: Now it's mandatory to save the current date to properly reset the statistics.

**#16** [Enhancement] LED Lights at start-up: Now the LED Lights fade in when starting the printer. They are synced up with the splash screen. 

**#17** [Enhancement] `st_init()` advanced in setup to minimize steppers noise on start-up. [dc10d3b](https://github.com/BCN3D/BCN3DSigma-Firmware/commit/dc10d3b5312a2b0f2e2180c81ed703dd9f416290)

**#18** [Enhancement] Now reading SD Cards is more robust when we insert/remove SD Cards.

**#19** [Enhancement] New G-Code: M530. Command is case sensitive!

**X**: X offset
**Y**: Y offset
**Z**: Z offset
**P**: z-prove offset

* M530: Change calibrations offsets

Format example: _**M530 X303.9 Y0.25 Z0.30 P-2.35.**_

