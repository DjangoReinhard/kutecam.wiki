# Setup a model

From main-menu -> *File*-menu you can choose "**open CAD File**" to load a 3D-model. Especially imported step-files may appear different oriented than on export time from freecad.

![load Model](res/kcw-mod001.jpg)

Therefore you can rotate the model (using spinboxes A/B/C) as well as move it (with spinboxes X/Y/Z).

Additionally you can add some comment, which will be added to generated gcode file.

![rotate and move Model](res/kcw-mod002.jpg)

When orientation and location of the model suits your needs, press the "**Set**"-Button.

![size workpiece](res/kcw-mod003.jpg)

Workpiece is created based on fix offset to model, so change to real workpiece size and model relative location. Keep in mind, that you may need a clamping plug, so reserve that dimension in mind. *Size* spinboxes shrink or enlarge workpiece, *position* spinboxes move workpiece relative to model.
With everything ok, press next "**Set**"-Button.

![size clamping plug](res/kcw-mod004.jpg)

Next step is sizing of the clamping plug. Spinbox values are the offsets from outer workpiece limits. When you want to prepare the workpiece and mill the clamping plug, select "**on top**"-Checkbox.
When your clamping plug is defined, press "**Set**"-Button to select your vise model.

![choose vise](res/kcw-mod005.jpg)

When your preparation of vise parts was successful, kuteCAM positions the vise right at the clamping plug. You may (re-)position each part of the vise independently to complete visual representation.

After pressing the last "**Set**"-Button your model is prepared to be saved as project file. Go to main-menu, "*File*"-menu and choose "**save Project as**".

Your model setup is complete. Save a duplicate of the stored project file, so you can start anytime with a fresh new model setup.

Continue reading with [Operations](Home)

---
[Wiki Home](https://github.com/DjangoReinhard/kutecam/wiki)
