# Contour Operation

Main purpose of this operation was the creation of open pockets:

![Contour Operation](res/kcw-contour001.jpg)

This operation works without preselection. Choose "**Operations**" -> "**New**" -> "**Contour**", select the tool to use and adjust cutting parameters.
Before creation of toolpath you need to change **Waterline** value. You see a small horizontal line, following the contour of the model. Choose an appropriate height and then select "**Operations**" -> "**Create Toolpath**".

Use **Depth** value to determine the depth of the pockets.

# NEW:
- support for **circular pockets**

  ![Circular pocket](res/kcw_c003.jpg)

- support for milling of **cylinders**

  ![Cylinder](res/kcw_c002.jpg)


## Note:
        if you need to select a different tool, set **Speed [Vc]** to 0. Only if speed is set to 0,
        the default cutting parameters of the new tools are imported.

        That step is used to protect your changes.

---
[Wiki Home](https://github.com/DjangoReinhard/kutecam/wiki)
