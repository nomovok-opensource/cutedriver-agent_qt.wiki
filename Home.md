# cuTeDriver Wiki

cuTeDriver is a TDriver fork. This Wiki page is under creation.

***

Once completed, this page will initially contain a barebones documentation and overview for the different cuTeDriver components. 

***

## The cuTeDriver components

### agent_qt

* Device: SUT (optional on Host)
* Requirements: Qt 5.x (+ some additional packages depending on distro and Wayland/X11, see .spec files for hints)
* Tested Platforms: Linux (Wayland & X11), Windows 7
* Tested Qt versions: Qt 5.2-5.4
* Description:

qmake CONFIG+=no_mobility (CONFIG+=no_webkit CONFIG+=wayland)
make
sudo make install
...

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

