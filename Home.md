## Welcome to the hydratool wiki!

This repository contains host software (Linux/Windows) for HydraBus with HydraFW firmware, a project to produce a low cost, open source multi-tool hardware for anyone interested in Learning/Developping/Debugging/Hacking/Penetration Testing for basic or advanced embedded hardware.

HydraBus: https://www.hydrabus.com & https://github.com/hydrabus

HydraFW: https://github.com/hydrabus/hydrafw

## Compatibility / dependencies:

* Hydratool is a GUI tool for HydraBus/HydraFw using Qt5.x framework in order to be used on any platform supported by Qt framework.

* It is tested on Windows7 & Ubuntu 16.x LTS(64bits) but it shall work on any other platform
Any feedback / pull request are welcome on this project.

* Qt libraries dependencies are (can be found in https://github.com/hydrabus/hydratool/blob/master/hydratool.pro):
  * core gui
  * widgets
  * serialport

## Documentation

* The actual Hydratool GUI has a main window mainly related to HydraBus+HydraNFC extension in order to display in real-time HydraNFC sniffed data for more details see https://github.com/hydrabus/hydrafw/wiki/HydraFW-HYDRANFC-guide#sniffer-iso14443a-with-unique-hard-real-time-infinite-trace-mode

* The second window (when we click on Terminal icon) is mainly a basic Terminal in order to communicate with HydraBus firmware hydrafw but can be used with any Serial Port ...

![HydraTool_v0_3_1_0](https://hydrabus.com/wp-content/uploads/2017/07/HydraTool_v0_3_1_0.png)

## How to Help

* [Task List / TODO](https://github.com/hydrabus/hydratool/wiki/Task-List)
* [Issues/Remarks or ask new features](https://github.com/hydrabus/hydratool/issues)
* Check you code with static analysis tool like CppCheck http://cppcheck.sourceforge.net
* Update/add guide/tutorial/video... in this wiki
