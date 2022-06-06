# Tool definition

Tool setup page consists of 3 areas:
- tool table list
- tool dimension settings
- cutting parameters

![Tool Definition](res/kcw003.jpg)

To create a new tool entry hit **[Insert]** key in list of tools.

**Properties** page contains the fixed properties of a tool, whereas  **Cutting Parameters** page contains default values, which can be overridden at each operation.

Value of *cutting depth* depends on the tool form. If the shank diameter is bigger than the flute diameter, **cutting depth** is *flute length*. If shank diameter is smaller than flute diameter, **cutting depth** is *free length*.
**cutting depth** is max. cutting depth, this tool can be used with.

![Tool Definition](res/kcw005.jpg)

**cutting depth** from *Cutting Parameters* is the depth of a single cut operation.

When you hit **Add** from *Cutting Parameters*, you can choose one of the material entries from [application setup](setup).

Once your tooltable is complete, goto main menu -> *File*-menu and choose "**save tools**". Your tooltable will be exported to a file which you can reload any time you want.

#### Continue with [Model setup](model)

---
[Wiki Home](https://github.com/DjangoReinhard/kutecam/wiki)
