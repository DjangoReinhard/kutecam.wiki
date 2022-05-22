# GCode Postprocessor

A postprocessor translates the logic from cad model into gcode for your machine.
Each dialect of gcode needs a new postprocessor.

Actually **kuteCAM** provides postprocessors for:
- Fanuc
- Heidenhain
- Sinumeric

A postprocessor is a Qt-plugin, which means, that it will be loaded at runtime. That means, that its pretty easy to add new plugins without changing or even rebuilding application.

Below *src* is a subdirectory called **pp** which contains the postprocessors.
Each directory contains a *CMakeLists.txt* and the sources.

Some gcode dialects have more in common, than they differ, so it makes sense to extract the common parts into a library. You'll find that library at **src/PPLib**. The common part of fanuc and Sinumeric has been extracted into class **DinPostProcessor**.

You don't have to use that library for your postprocessor, but you need to create a class implements **PostProcessor** interface. Well, C++ don't have interface, so **PostProcessor** is an abstract class without methods. Just pure virtual declarations.

A new postprocessor might look like:
```
class YourPostProcessor : public PostProcessor
{
  Q_OBJECT
  Q_INTERFACES(PostProcessor)
  Q_PLUGIN_METADATA(IID "PostProcessorPlugin_iid" FILE "yourPP.json")

public:
  explicit PPFanuc(QObject* parent = nullptr);
  virtual ~PPFanuc() = default;

  };
```

**The Qt-macros above** _"public:"_ **are important!**
The lowest child class has to declare the interface, the plugin implements. So the runtime can validate the plugin on loading.
Copy that macros unchanged. Just change the json-filename at your choice. The json-file must exists, but may be empty (which means, it has to contain opening and closing curly brackets).

When a new postprocessor is ready, nothing needs to be changed in **kuteCAM** application. Just start the app, and it will find and load your plugin.
