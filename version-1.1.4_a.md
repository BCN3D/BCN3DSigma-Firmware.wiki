Changes of the version `1.1.4_a`

• #1 BUG during purge : Crash when we did spam on purge button.

• #2 Thermal runaway protection: Activated the machine protect system in case of termistor failure, printer do not burn itself.

• #3 Adjust filament purge bug: Similar problem like #1 when we did spam on purge button

• #4 Bug Stop Print: System crashed sometimes when we stop the printer.

• #5 Bug Print Settings Button: System crashed often when we change the window and in the same time printer request the data settings values. In those cases, printer could be busy while we are pressing the button. Now, Printer waits until printer is not busy.

• #6 New processing window after stop print: That's a preventive window to make sure that we do not do another operation during the Stopping print.

• #7 Timing Insert/Remove filament reduction considerable: Now, printer starts to heat up just when we press INSERT/REMOVE button. Before printer starts to heat up after doing all platform movements.

• #8 Keep printer heated after doing filament conditioning: Now, printer keeps heated after doing Purge, Insert and Remove Filament as well. Before only keeps heated after doing preheat.

• #9 Deleted the Insert first window confirmation: Deleted to make quicker that process

• #10 Some problems on Pause/Resume Print: Added a new progress window during the pause extruders movements to make sure that we do not execute another Gcode Command. After Resume, it is not necessary.

• #11 Bug Adjust filament purge and accept: When we pressed at the same time purge and accept,  the machine crashed because we execute 2 Gcodes at the same time. Now, when we press purge we can not do accept while extruder is purging and when we press accept show us a progress window.

• #12 Some speeds movements adjusted: Some speeds movements have been adjusted to make less noisy and quicker those movements.

• #13 Some movements have been deleted or changed: Unnecessay or incoherent movements have been fixed. In upcomimg updates, more will be fixed.

• #14 EEPROM version updated: Now V13 and before V12. This update means that we EEPROM values will be reset once after first start.

• #15 New Mcodes: M510 and M520: M510-Change temps left hotend config and M520-Change temps right hotend config. Format: e.g. M510 i210 r170 b70 p210.

• #16 M505 command changes: Now when we reset the statistics, we save the date.

