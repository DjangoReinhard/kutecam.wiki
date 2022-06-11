# GCode generation

As written in [Application Setup](setup) you can choose a postprocessor and whether to generate a separate file for each operation or whether to generate all operations into a single gcode file.

![Intro](res/kcw-gen001.jpg)

create your Operations based on selection and cutting parameters and excute **Main-menue -> Operations -> Create Toolpath**.

If you like, you can preview a toolpath based motion at **Main-menu -> Operations -> Simulate**

Toolshape is generated based on your informations in tooltable.

- Control speed with dial control (use mouse wheel)
- Stop/resume any time you like
- restart simulation

![Simulation](res/kc_sim01.jpg)

When the toolpath is what you want, you can generate your gcode by **Main-menue -> Operations -> Generate GCode**. It uses the active Postprocessors from [Settings](setup).

        For your convenience I added an editor (well actually more of a viewer)
        which shows **gcode** with **syntax coloring**.
        Generated file will be loaded automatically into editor.
        Syntax coloring works for Fanuc, Heidenhain and Sinumeric code.
