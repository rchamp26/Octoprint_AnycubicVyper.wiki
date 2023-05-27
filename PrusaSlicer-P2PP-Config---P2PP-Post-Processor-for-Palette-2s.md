- [PrusaSlicer](https://www.prusa3d.com/page/prusaslicer_424/) for Slicing models on my laptop. Amazing tool! I prefer it over Cura and other Slicer programs
-  [P2PP](https://github.com/tomvandeneede/p2pp) - Palette 2 Post Processing Tool for PrusaSlicer/Slic3r PE
   * Manual for setting up P2PP for the Palette2 is here [https://github.com/tomvandeneede/p2pp/blob/master/docs/P2PP%20user%20manual.pdf](https://github.com/tomvandeneede/p2pp/blob/master/docs/P2PP%20user%20manual.pdf)


### My PrusaSlicer P2PP Printer Settings
#### Start GCODE
For the Vyper, I noticed I needed to make the `SPLICEOFFSET` a bit longer than recommended in the P2PP docs to get the proper transitions right. Still have a little work to do on load/unload amounts for white. The `EXTRAENDFILAMENT` I adjusted to 550mm. which ends the filament after a job right before the filament runout sensor. 
```
G28 ; home all axes
G1 Z5 F5000 ; lift nozzle
M355 S1; turn on led
;P2PP PRINTERPROFILE=e3eeea2f1e5f9d8d
;P2PP LINEARPINGLENGTH=350
;P2PP SPLICEOFFSET=73
;P2PP MINSTARTSPLICE=100
;P2PP MINSPLICE=80

;P2PP MATERIAL_DEFAULT_0_0_0
;P2PP MATERIAL_PLA_PLA_0_0_0
;P2PP EXTRAENDFILAMENT=550
```

#### End GCODE
```
M104 S0 ; turn off temperature
G28 X0  ; home X axis
M84     ; disable motors
M355 S0; turn off led
```

#### Before Layer Change GCODE
```
;BEFORE_LAYER_CHANGE
G92 E0.0
;[layer_z]
```

#### After Layer Change GCODE
```
;AFTER_LAYER_CHANGE 
;LAYER [layer_num]  
;LAYERHEIGHT [layer_z]
```