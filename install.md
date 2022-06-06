# Installation
## build and install kutecam

### Requirements
- Qt5 (5.12 at time of writing)
- opencascade (7.6 at time of writing)
- cmake build system

### Build kuteCAM
- copy file ```sample/Interface.cmake``` to a directory of your choice.
- change toplevel ```CMakeLists.txt``` so that **CMAKE_MODULE_PATH** matches directory, where you copied ```Interface.cmake``` to.
- run **cmake-gui** or use **QtCreator** (*and ignore warnings from opencascade*)

## Note:
        actually there exists no installation routine for kuteCAM,
        so you have to run it from your build directory.

#### Continue with [Application setup](setup)

---
[Wiki Home](https://github.com/DjangoReinhard/kutecam/wiki)
