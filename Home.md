# cuTeDriver Wiki

cuTeDriver is a TDriver fork. This Wiki page is under creation.

***

Once completed, this page will initially contain a barebones documentation and overview for the different cuTeDriver components. 

***

## Overview

cuTeDriver is a TDriver fork. 

TDriver is a framework for remote execution, automatic testing, regression testing and even automated performance measurement for any Qt-based application.

A full cuTeDriver/TDriver setup consists of the following:
* **SUT**, or system-under-testing. This can be a device or Virtual Machine, and is not limited to only Linux-based platforms, anything that runs Qt-based applications can be used.
* A **Host**, which can be used to run automated testing runs or remote execution on the SUT.
* **TCP/IP Connection** between Host and SUT, through which the two platforms communicate with each other.

![TDriver Architecture.](https://github.com/nomovok-opensource/cutedriver-agent_qt/blob/master/wiki-elements/tdriver_architecture.jpg?raw=true)

Applications can be remotely controlled either via the Visualizer application, or through using Ruby-based scripts. 

## The cuTeDriver components

### agent_qt

* Device: SUT (optional on Host)
* Requirements: Qt 5.x (+ some additional packages depending on distro and Wayland/X11, see .spec files for hints)
* Tested Platforms: Linux (Wayland & X11), Windows (7/8)
* Tested Qt versions: Qt 5.2-5.4
* Description: agent_qt is the 

[[Setting up and running agent_qt.|Setup: agent_qt]]

### driver

* Device: Host
* Requirements: Qt 5.x, Ruby 1.9.X->
* Tested Platforms: Linux (gem compiles and installs fine on Windows, not tested due to visualizer issues)
* Tested Qt versions: Qt 5.2-5.4
* Tested Ruby versions: 1.9.1, 2.1.6
* Description:

...

### sut_qt

* Device: Host
* Requirements: Qt 5.x, Ruby 1.9.X->, driver
* Tested Platforms: Linux (gem compiles and installs fine on Windows, not tested due to visualizer issues)
* Tested Qt versions: Qt 5.2-5.4
* Tested Ruby versions: 1.9.1, 2.1.6
* Description:

...

### visualizer

### sut_qt

* Device: Host
* Requirements: Qt 5.x, Ruby 1.9.X->, driver, sut_qt
* Tested Platforms: Linux (interface issues on Windows)
* Tested Qt versions: Qt 5.2-5.4
* Tested Ruby versions: 1.9.1, 2.1.6
* Description:

