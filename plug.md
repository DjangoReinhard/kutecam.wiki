# Clamping Plug Operation

Before you can use your workpiece on a 5-axis milling machine, you need to create a clamping plug.
That's what this operation is about.

Select "**on top**"-Checkbox and create the same clamping plug as with your model setup. Save that model setup as separate project.

![Clamping Plug Operation](res/kcw-plug001.jpg)

Load the project with the clamping plug on top and from main-menu choose "**Operations**" -> "**New**" -> "**Clamping Plug**".
Select the tool to use and adjust the cutting parameters.

When done, choose "**Operations**" -> "**Create Toolpath**". When you need to change cutting parameters, just execte "**Create Toolpath**" again.

With "**Operations**" -> "**Generate GCode**" you can store the commands used to mill that part.

## Note:
        if you need to select a different tool, set **Speed [Vc]** to 0. Only if speed is set to 0,
        the default cutting parameters of the new tools are imported.

        That step is used to protect your changes.

---
[Wiki Home](https://github.com/DjangoReinhard/kutecam/wiki)
