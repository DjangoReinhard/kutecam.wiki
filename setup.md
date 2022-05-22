# Application Setup

from mainmenu, go to menu **"Setup"** and select submenu item **"Preferences"**.

## first section are the preferences for gcode generation

![application setup](res/kcw001.jpg)

### Behaviour of rotation axis
define which part of the machine rotates: table (workpiece) or spindle (tool). This information is used on gcode generation.

### File creation
Select the preprocessor that matches gcode variant of your machine.

Then choose, whether you like gcode of all operations in one single file, or one file for each operation. Separate files for each operations are supposed for machines without tool changer, so these files don't contain tool change commands.

In case you like to have tool change commands in separate files anyway, select that checkbox.

## Material

![application setup](res/kcw002.jpg)

List of material is just a list of "words" used as keyword to separate and identify working parameters of each tool. Setup of tools has its own [wiki-page](tools).


## Vises

![application setup](res/kcw004.jpg)

you can use the provided vise or a model you created or just download the model of your vise. In case you download a model from your vise vendor, its good to prepare the model with freecad before using it in kuteCAM.

### prepare downloaded vise model
I explain the steps necessary to use a downloaded vise model (i.e. Lang macrogrip) with kuteCAM.

![download default](res/kcw-v001.jpg)
As you can see, orientation of the vise does not match default workspace orientation (z-axis is up) and all vise parts are contained in the same model (kuteCAM needs separate files for each part).
A vise consists of a left and right clamping jaw and (optionally) a middle part (the body).

To ease orientation and positioning of the parts in freecad add a cone to the drawing (part workspace). In cones properties set "Radius1" to **0**. Cone is oriented top down and the tip is at 0/0/0
Guess you know freecad, so just rotate the vise parts and then move them relative to the cone.

![ready for export](res/kcw-v002.jpg)
Here you see the clamping jaw rotated and moved, so that the cone points to 0/0/0 of the clamping jaw. The middle part can be moved relative to the clamping jaw and the right clamping jaw can be adjusted accordingly.
When all parts are located at the right position, select each part once and export it to a new model file (preferrable brep-format).

Back in kuteCAM, you can load each model to its appropriate place. You'll see a preview on the right. Add a name for your vise and press **Add**.

#### Continue with [Tool setup](tools)

---
[Wiki Home](https://github.com/DjangoReinhard/kutecam/wiki)
