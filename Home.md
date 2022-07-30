# Welcome to the kuteCAM wiki!

kutecam is intended to create gcode from 3d model data. Allthough I use blender as CAD and for so have only stl as exchange format, **kuteCAM** currently supports only step- and brep-file as model input data. (brep-format seems to be more reliably *IMHO*). Freecad does a good job on format conversion, so its pretty easy to convert from stl to step and/or from step to brep ...


![Intro](res/kc013.jpg)

- ## [Installation](install)
- ## [Application Setup](setup)
- ## [Model Setup](model)
- ## [Helpers](helpers)
- ## Operations
    - ### [Clamping Plug Operations](plug)
    - ### [Drill Operations](drill)
    - ### [Contour Operations](contour)
    - ### [Notch Operation](notch)
    - ### [Sweep Operation](sweep)
- ## [GCode generation](gcode)
- ## [GCode simulation](simulate)
- ## [GCode postprocessors](postproc)

-

## Work in progress! Currently working:
- #### different selections for drill cycles
- #### milling of plane faces (*see sweep*)
- #### milling of open pockets (concave contours)
- #### milling of clamping plugs  
- #### milling of vertical faces (*see sweep*)
- #### milling of circular pockets (*see contour*)
- #### milling of a cylinder above a face (*see contour*)
- #### milling of open notches
- #### implemented postprocessors (implemented as Qt-plugin):
   - Fanuc
   - Heidenhain
   - Sinumeric

### Support of other languages:
   - actually english and german
