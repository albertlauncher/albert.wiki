## How to install albert

There are two ways getting albert: Using a package manager or building albert from the sources. Using a package manager is highly recommended, since it is less error prone and the necessary dependencies are pulled automatically.

### Installing albert using package managers
Currently albert is not in any of the major repositories. At least some user repositories contain it. Hopefully there will be more in future:

**Archlinux (Official)**
```
yaourt albert
```

**Fedora ([rabin-io](https://github.com/rabin-io) copr repo)**
```
dnf copr enable rabiny/albert
dnf install albert
```

**Ubuntu (Thanks to [flexiondotorg](https://github.com/flexiondotorg))**
```
sudo apt-add-repository ppa:flexiondotorg/albert
sudo apt-get update
sudo apt-get install albert
```

### Building and installing albert from sources

Building from sources is the least convenient, but most flexible way. The build process is trivial, but you have to manage the dependencies on your own. Before you can start building albert you need some libraries. Basically the required libraries comprise the [Qt Essentials](http://doc.qt.io/qt-5/qtmodules.html#qt-essentials) since this is a Qt project, [Qt X11 Extras](doc.qt.io/qt-5/qtx11extras-index.html) for Hotkey on Linux and [muparser](http://muparser.beltoforion.de/) for the calculator. [Qt Svg](http://doc.qt.io/qt-5/qtsvg-index.html) is optional but highly recommended, since it is needed to display svg images. A C++ compiler and CMake is needed to build albert. Here are some hints for the package names on some operating systems:

**Arch Linux**    
`sudo pacman -S --needed gcc cmake qt5-base qt5-x11extras qt5-svg muparser`
		
**Ubuntu 14.04 and newer**    
`sudo apt-get install g++ cmake qtbase5-dev libqt5x11extras5-dev libqt5svg5 libmuparser-dev`

To build and install albert use the following commands:
```
cmake . -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=Release
make
sudo make install
```
If you intent to report issues it may be of use to chose the `CMAKE_BUILD_TYPE=Debug`. This will make the binary print more verbose error messages. Depending on 

## How to use albert
The use of albert is as a launcher is though to be. The launcher is shown with the hotkey. Since a launcher without hotkey is useless, you will be forced to set it on first start. If the launcher is visible, you can type queries, which are handled by the enabled extensions. The matches are shown in a list below the input line. You can use the traditional ways to navigate in the list to browse and finally activate the matches. Currently there are the following keys and keycombinations available:

Key  | Action
------------- | -------------
Tab  | Show/hide alternative actions for the item
Alt+F4 | Quit albert
Alt+, | Show the settings dialog
Arrow Up | If no item is selected, iterate over the recent queries
Enter | Activate the selected item

## Frequently asked questions

**Can I autostart Albert?**

Atm there is no autostart option, since this application is meant to be desktop agnostic and there is no standard way to achieve this. The most promising approach for the future is the XDG [Desktop Application Autostart Specification](http://standards.freedesktop.org/autostart-spec/autostart-spec-latest.html) but not all desktop environments do support it. Link the desktop file into your autostart directory:

```
ln -s /usr/share/applications/albert.desktop .config/autostart/
```

**Can I set the application albert uses to open an item?**

Unless explicitely defined by the responsible extension, albert uses the system defaults. They are manages by your desktop environment and defined as stated in the freedesktop.org [Association between MIME types and applications](http://standards.freedesktop.org/mime-apps-spec/mime-apps-spec-1.0.html) standard. See the [Arch Linux](https://wiki.archlinux.org/index.php/Default_applications#MIME_types_and_desktop_entries) [Debian]
(https://wiki.debian.org/MIME) wiki for a human readable version of the standard. One generic way to change those associations is `xdg-mime`. Check the manual for more informations.

**`FATAL: FATAL: Stylefile not found: Standard` What the hell?**

Obviously you _**did not**_ install albert. The installation process places the stylefiles, icons and libraries in the correct place. If you don't install albert and just run it, it will not find all of those.
