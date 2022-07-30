# Notch Operation

A notch Operation is used to mill a notch, which consists of a bottom face between 2 parallel walls.

![Notch Operation](res/kcw_not00.jpg)

Select a face and 2 lines from the walls and then select
 "**Operations**" -> "**New**" -> "**Notch**".

Choose an appropriate Tool, change the cutting parameters and create the toolpath by "**Operations**" -> "**Create Toolpath**".
Although obvious - diameter from selected tool must be smaller than width of selected notch.

As with other toolpaths, you can simulate the created work paths.

![Notch Operation](res/kcw_not01.jpg)

## Note:
        if you need to select a different tool, set **Speed [Vc]** to 0. Only if speed is set to 0,
        the default cutting parameters of the new tools are imported.

        That step is used to protect your changes.

---
[Wiki Home](https://github.com/DjangoReinhard/kutecam/wiki)
