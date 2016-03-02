# Contributing
* Be patient!
  * Your contribution will gladly be reviewed, but free time is an expensive resource.
* Discuss your future contribution with us before coding it!
  * Let's avoid duplicate work! Besides, the specification could be clarified this way.

## QA / Portability
* Port GSThread to std::thread => started by krysto
* Port core thread to std::thread
* C11 aligned_alloc
* C++11 alignof/alignas syntax
* Replace volatile/lock-free queue with real C++ atomic
* [C++11 auto port](http://clang.llvm.org/extra/clang-modernize.html). Initial requirement: drop XP and support Clang/LLVM
* [Clean header include](https://github.com/include-what-you-use/include-what-you-use). Investigate.
* Address sanitizer (GCC or Clang) and other sanitizers.
* Valgrind (not sure it can run PCSX2, maybe limit the scope to plugins)
* Reformat the core/plugin to a constant style with tool like astyle
* Support Windows/Mac OS X in CMake

## GUI
* Check Linux chapter. Various improvements are actually cross-platform! ;)

## Linux

You're welcome to the [Linux contribution thread](http://forums.pcsx2.net/Thread-Areas-of-interest-for-new-linux-developers) to have full details. Here is a handy list of features need implementation. Feel free to propose new ones.

### House keeping and general compilation
* Clean up warnings
  1. Same as GCC flags but without the need of complete test.
* Clean up GCC flags
  1. Put default global flags in cmake/BuildParameters.cmake\\
  2. Try to use standard flags as much as possible (aka On). Extensive tests must be done to validate a flag update.
* Speed comparison Clang/GCC
* Add missing/update copyright headers
* LTO support => started by prudho
* PGO support

### Core
* Support XZ compressed ISOs

### GSdx
* Fix OpenGL. I would advice to compare DirectX trace vs OpenGL trace.
* Implement DirectX features on OpenGL (and vice versa, if applicable)(video recording, etc.)
* Finish shader subroutine usage (find a way to clean shaders and avoid duplication)
* Finish buffer storage
* OSD => started by Gregory in a [branch](https://github.com/PCSX2/pcsx2/tree/gsdx-ogl-osd) , Feel free to pick it up :) 
* Gameplay recording

### CDVD
* Port CDVDgiga to Linux?

### zzogl
* Reduce OpenGL requirement to 3.3 with OpenGL 4 extension
* Use multibind
* Fix EGL
* Port GLSL to window
* Drop old GLSL backend (and much later Nvidia CG)

### Debian package
* Needs a refresh to the latest standard
* Clean Debian/copyright => debmake -k

## Very long term features
Those features will require a lot of work, and an organized long-term effort.
* PS2 ROM re-implementation (wrongly named HLE BIOS)
* 64-bit port (32-bit yields better performance for the moment)
* Android X86 port
* Linux ARM port
* Mac OS X support