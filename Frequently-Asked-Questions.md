### Can I autostart Albert?

Atm there is no autostart option, since this application is meant to be desktop agnostic and there is no standard way to achieve this. The most promising approach for the future is the XDG [Desktop Application Autostart Specification](http://standards.freedesktop.org/autostart-spec/autostart-spec-latest.html) but not all desktop environments do support it. Link the desktop file into your autostart directory:

```
ln -s /usr/share/applications/albert.desktop .config/autostart/
```

### Can I set the application albert uses to open an item?

Unless explicitely defined by the responsible extension, albert uses the system defaults. They are managed by your desktop environment and defined as stated in the freedesktop.org [Association between MIME types and applications](http://standards.freedesktop.org/mime-apps-spec/mime-apps-spec-1.0.html) standard. See the [Arch Linux](https://wiki.archlinux.org/index.php/Default_applications#MIME_types_and_desktop_entries) [Debian]
(https://wiki.debian.org/MIME) wiki for a human readable version of the standard. One generic way to change those associations is `xdg-mime`. Check the manual for more informations.

###`FATAL: FATAL: Stylefile not found: Standard`, where is it?

Obviously you did not **_install_**  albert. The installation process places the stylefiles, icons and libraries in the correct place. If you don't install albert and just run it, it will not find all of those.

### Can I let albert ignore certain folders?

Yes. Create a file called ".albertignore" into the parent folder. Fill it with expressions you want to ignore. One per line. The ignores supports [wildcard matching](http://doc.qt.io/qt-5/qregexp.html#wildcard-matching)