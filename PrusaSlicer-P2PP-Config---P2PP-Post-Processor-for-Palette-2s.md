- [PrusaSlicer](https://www.prusa3d.com/page/prusaslicer_424/) for Slicing models on my laptop. Amazing tool! I prefer it over Cura and other Slicer programs
-  [P2PP](https://github.com/tomvandeneede/p2pp) - Palette 2 Post Processing Tool for PrusaSlicer/Slic3r PE
   * Manual for setting up P2PP for the Palette2 is here [https://github.com/tomvandeneede/p2pp/blob/master/docs/P2PP%20user%20manual.pdf](https://github.com/tomvandeneede/p2pp/blob/master/docs/P2PP%20user%20manual.pdf)


# My PrusaSlicer P2PP Printer Settings


# Printer Settings

## General
![image](https://github.com/rchamp26/Octoprint_AnycubicVyper/assets/46940374/fd72c8b2-6cce-4147-b06e-0ed73134e473)

## Custom GCODE
![image](https://github.com/rchamp26/Octoprint_AnycubicVyper/assets/46940374/850e3905-f1c9-4742-92f1-41d117707a26)

### Start GCODE
```
G21 ;metric values
G90 ;absolute positioning
M82 ;set extruder to absolute mode
M107 ;start with the fan off
G28 X0 Y0 ;move X/Y to min endstops
G28 Z0 ;move Z to min endstops
G0 Z0.2 F1800 ; move nozzle to print position
G92 E0 ; specify current extruder position as zero
G1 Y10 X180 E50 F1200 ; extrude a line in front of the printer
G92 E0 ; specify current extruder position as zero
G0 Z20 F6000 ; move head up
G1 E-7 F2400 ; retract
G04 S2 ; wait 2s
G0 X0 F6000 ; wipe from oozed filament
G1 E-1 F2400 ; undo some of the retraction to avoid oozing
G1 F6000 ; set travel speed to move to start printing point
M355 S1 ; led on
M117 Printing...
G5

;P2PP PRINTERPROFILE=e3eeea2f1e5f9d8d
;P2PP LINEARPINGLENGTH=350
;P2PP SPLICEOFFSET=35
;P2PP MINSTARTSPLICE=100
;P2PP MINSPLICE=80

;P2PP MATERIAL_DEFAULT_0_0_0
;P2PP MATERIAL_PLA_PLA_0_0_0
;P2PP EXTRAENDFILAMENT=550
```
### End GCODE
```
G4 ; wait
G92 E0
G1{if max_layer_z < max_print_height} Z{z_offset+min(max_layer_z+30, max_print_height)}{endif} ; move print head up
M104 S0 ; turn off temperature
M140 S0 ; turn off heatbed
M355 S0 ; led off
M107 ; turn off fan
G1 X0 Y200 F3000 ; home X axis
M84 ; disable motors
```

### Before Layer Change
```
;BEFORE_LAYER_CHANGE
G92 E0.0
;[layer_z]
```

### After Layer Change
```
;AFTER_LAYER_CHANGE 
;LAYER [layer_num]  
;LAYERHEIGHT [layer_z]
```

### Color Change GCODE
```
M600
```

### Pause Print GCODE
```
M601
```

## Machine Limits
![image](https://github.com/rchamp26/Octoprint_AnycubicVyper/assets/46940374/2756b90b-bbb0-4b33-a77a-ef6f14c39a23)


## Extruder 1 
![image](https://github.com/rchamp26/Octoprint_AnycubicVyper/assets/46940374/67975866-be44-4882-9164-27fa0da186fd)

## Extruder 2
![image](https://github.com/rchamp26/Octoprint_AnycubicVyper/assets/46940374/3f26271a-b168-4c86-afd4-fc31fab608bc)

## Extruder 3
![image](https://github.com/rchamp26/Octoprint_AnycubicVyper/assets/46940374/cb62d945-ffc5-49b1-aba7-ab533f4324d9)

## Extruder 4
![image](https://github.com/rchamp26/Octoprint_AnycubicVyper/assets/46940374/e6d5c7c9-b998-4078-b95d-c95082c39faf)


## Single Extruder MM Setup
![image](https://github.com/rchamp26/Octoprint_AnycubicVyper/assets/46940374/276ab4f9-1666-4ab2-981f-04b6f954d2f5)

