# Welcome to the kuteCAM wiki!

kutecam is intended to create gcode from 3d model data.
Actually step- and brep-file format is supported as model input data. (brep-format seems to be more reliably *IMHO*).

![Intro](res/kc013.jpg)

- ## [Installation](install)
- ## [Application Setup](setup)
- ## [Model Setup](model)
- ## Operations
    - ### [Clamping Plug Operations](plug)
    - ### [Drill Operations](drill)
    - ### [Contour Operations](contour)
    - ### [Sweep Operation](sweep)
- ## [GCode generation](gcode)
- ## [GCode postprocessors](postproc)

-

## Work in progress! Currently working:
- #### different selections for drill drill cycles
- #### milling of plane faces
- #### milling of open pockets (concave contours)
- #### milling of clamping plugs
- #### milling of vertical faces
- #### implemented postprocessors:
   - Fanuc
   - Heidenhain
   - Sinumeric

## Helpers
To be able to select small invisible parts, you can hide half of view, so all internals are accessible

![Helpers](res/kcw006.jpg)
