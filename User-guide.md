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

**Ubuntu (Thanks to [webupd8](http://www.webupd8.org/))**
```
sudo add-apt-repository ppa:nilarimogard/webupd8
sudo apt-get update
sudo apt-get install albert
```

### Building and installing albert from sources

Building from sources is the least convenient, but most flexible way. The build process is trivial, but you have to manage the dependencies on your own. Before you can start building albert you need some libraries. Since there are a lot of known bugs stemming from Qt itself, Qt 5.3 is the least supported version (this may raise in future!). Generally albert will compile from above 5.1, but there are no workarounds for known bugs caused by Qt below 5.3.

#### Requirements

Basically the required libraries comprise the [Qt Essentials](http://doc.qt.io/qt-5/qtmodules.html#qt-essentials), since this is a Qt project, [Qt X11 Extras](doc.qt.io/qt-5/qtx11extras-index.html) for Hotkey on Linux, [Qt Svg](http://doc.qt.io/qt-5/qtsvg-index.html) for svg rendering and [muparser](http://muparser.beltoforion.de/) for the calculator. A C++ (minimum C++11) compiler and CMake (>=2.8.11) is needed to build albert. Here are some hints for the package names on some operating systems:

**Arch Linux**    
`sudo pacman -S --needed gcc cmake qt5-base qt5-x11extras qt5-svg muparser`
		
**Ubuntu 14.04 and newer**    
`sudo apt-get install g++ cmake qtbase5-dev libqt5x11extras5-dev libqt5svg5-dev libqt5sql5-sqlite libmuparser-dev`

#### Compilation

To build and install albert use the following commands:
```
cmake . -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=Release
make
sudo make install
```
(If you intend to report issues, add `-CMAKE_BUILD_TYPE=Debug` to make the binary print verbose error messages.)

## How to use albert
The use of albert is as a launcher is thought to be. The launcher is shown with the hotkey. If the launcher is visible, you can type queries, which are handled by the enabled extensions. The matches are shown in a list below the input line. You can use the common way to navigate in the list to browse and finally activate the matches. Currently there are the following keys and keycombinations available:

Key  | Action
------------- | -------------
<kbd>Esc</kbd> | Hide Albert
<kbd>Tab</kbd>  | Show/hide alternative actions for the item
<kbd>Enter</kbd> | Activate the selected item
<kbd>Ctrl</kbd>+<kbd>,</kbd><br><kbd>Alt</kbd>+<kbd>,</kbd> | Show the settings dialog
<kbd>⬆</kbd>,<kbd>⬇</kbd>,<br><kbd>PgUp</kbd>,<kbd>PgDn</kbd>,<br><kbd>Home</kbd>,<kbd>End</kbd> | Navigation. If the first item is selected, <kbd>⬆</kbd> iterates though the query history.
<kbd>Ctrl</kbd>+<kbd>⬆</kbd><br><kbd>Ctrl</kbd>+<kbd>⬇</kbd> | Navigate in query history
<kbd>Alt</kbd>+<kbd>F4</kbd> | Quit albert

### Extensions

There are a few extensions that get shipped together with the main albert core.

#### MPRIS Control Center (coming with 0.8.12)

This extension is for linux only. It lets you control running MPRIS-capable media players like Rhythmbox or VLC.
MPRIS (Media Player Remote Interfacing Specification) is a protocol that enables media players to be controlled via DBus.
Currently this extension supports the following commands:
- Play
- Pause
- Next
- Previous
- Stop

Just enter the action you want to perform (like "play" to start playback) and there will be an entry for every player that is running and the action is applicable.
I.e. when you have only one player running and it's already playing, the Play-entry will not occure. 
Or; when you have two players running and one is playing, "next" will yield two entries. One for each player.

If the media player supports the Raise method it can also be brought to front with albert.
This may or may not work as well depending on the implementation of the Raise method within the media player.
**But** there is no seperate entry to raise the player, this is an alternative action attached to all MPRIS-entries.

This extension requires `libQt5DBus.so` to be installed.

#### VirtualBox

This extension lets you control your VirtualBox VMs. It supports various states in which the VM can be:
- starting/restoring/saving/stopping : All controls are disabled
- poweroff/aborted/saved : This VM can be **started**
- running : This VM can be **paused**, saved and stopped
- paused : This VM can be **resumed**, saved and reset

The **bold** options are the main actions that will get executed if the entry is hit. The other ones are alternative actions.

Type in the name of the VM you want to manipulate and an entry will appear.
