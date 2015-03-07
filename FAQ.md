## Usage

### Are there any hotkeys?
Yes. Until now "F4" quits the application and "Alt+," (Ctrl+, soon) opens the settings.

### Can I autostart Albert?
Atm there is no autostart option, since this application is meant to be desktop agnostic and there is no standard way to achieve this. The most promising approach for the future is the XDG [Desktop Application Autostart Specification](http://standards.freedesktop.org/autostart-spec/autostart-spec-latest.html) but not all desktop environments do support it. Take a look at the [archwiki](https://wiki.archlinux.org/index.php/Autostarting#Desktop_entries) for instructions on how to autostart Albert.

#### Faster?
    $ cp /usr/share/applications/albert.desktop .config/autostart/
(If this does not work your distribution is just ignorant and sucks pretty hard and you shall be punished for using it :smile: )


### Can I set the application albert uses for a list entry? 
Yes and no. Albert itself can not set the applications used. Albert uses the default applications set by the system, which is defined as stated in the freedesktop.org [Association between MIME types and applications](http://standards.freedesktop.org/mime-apps-spec/mime-apps-spec-1.0.html) standard, if the major DEs dont do their own bulls***. See the [archwiki](https://wiki.archlinux.org/index.php/Default_applications#MIME_types_and_desktop_entries) where to set those defaults.

#### tl;dr blahblah ... tell me how!
    $ xdg-mime query filetype foo.jpg                # Get the mimetype of the file
    image/jpeg
    $ xdg-mime default gwenview.desktop image/jpeg   # Set a new association

If you did not get it read `man xdg-mime`
