# Sweep Operation

A sweep Operation is used to create a plane surface. Default usage is to create a horizontal plane. Rotate the model until the face of interest is horizontal. Then click on the face so that it changes its color.

Then choose "**Operations**" -> "**New**" -> "**Sweep**".

Select the tool to use and adjust the cutting parameters. Selecting "**Operations**" -> "**Create Toolpath**" will create the toolpath.

![Sweep Operation](res/kcw-sweep001.jpg)

If the cutpart (colored in cyan) is not the part you want to cut, toggle "**invert In/Out**"-Checkbox and choose "**Operations**" -> "**Create Toolpath**" again.

![Sweep Operation](res/kc002.jpg)

With "**Operations**" -> "**Generate GCode**" you can store the commands to a file usable to execute on your machine to mill that job.

An extended usage of sweep Operation is the creation of a vertical surface:

![Sweep Operation](res/kc010.jpg)

Select the faces of interest and ensure, that their orientation is vertical.

**Note**: This actually works with the three top faces, but not every situation is already covered.

## Note:
        if you need to select a different tool, set **Speed [Vc]** to 0. Only if speed is set to 0,
        the default cutting parameters of the new tools are imported.

        That step is used to protect your changes.

---
[Wiki Home](https://github.com/DjangoReinhard/kutecam/wiki)
