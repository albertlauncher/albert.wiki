# Outsource hotkey handling

Some environments are problematic when it comes to hotkeys (Gnome, Wayland, etc…).  A generic solution is to let your desktop environment handle the hotkey registration. Bind the hotkey to the command you want it to run, e.g. 

```bash 
albert toggle
```

Note that this runs a new albert instance, which is relatively heavy. Another approach is to pipe the command you want to send directly into the albert IPC socket `$HOME/.cache/albert/ipc_socket` (before v0.21: `$HOME/.cache/albert_socket`) using less heavy tools like netcat: 

```bash
# Using netcat-openbsd
echo -n toggle | nc -U ~/.cache/albert/ipc_socket

# Using socat
echo -n toggle | socat - ~/.cache/albert/ipc_socket
```

Note that you have to explicitly invoke a shell if your desktop environment does not do this for you (Gnome!):

```bash
sh -c "echo -n toggle | socat - ~/.cache/albert/ipc_socket"
```

* [Gnome keyboard shortcuts manual](https://help.gnome.org/users/gnome-help/stable/keyboard-shortcuts-set.html.en) 
* [KDE keyboard shortcuts manual](https://docs.kde.org/stable5/en/khelpcenter/fundamentals/shortcuts.html) 

# Launch albert with trigger

```bash
albert show "trigger "
```

will open the running instance and set a text. You can omit the quotation marks, but your shell may trim the spaces.

# Using xcb / Avoid Wayland

```bash
# Do not set QT_QPA_PLATFORM as it will propagate to launched apps
albert --platform xcb
```

# Gnome appearance and auto dark mode

Install [QGnomePlatform](https://github.com/FedoraQt/QGnomePlatform). QGnomePlatform project is unmaintained and no longer actively developed, however there is nothing else providing that good integration (afaik). Note that QGnomePlatform sets styles and such (read [more](https://jgrulich.cz/2023/03/08/explained-qgnomeplatform-and-adwaita-qt/#QGnomePlatform)). So using `QT_STYLE_OVERRIDE`/`--style` may not work as expected. Run Albert using:

```bash
# Do not set QT_QPA_PLATFORMTHEME as it will propagate to launched apps
albert --platform-theme gnome
```


![Bildschirmfoto vom 2024-04-10 18-52-37](https://github.com/albertlauncher/albert/assets/3252315/7e80cf32-fd3d-4cf7-8340-852e7b089551)
![Bildschirmfoto vom 2024-04-10 18-52-42](https://github.com/albertlauncher/albert/assets/3252315/38cc3b6c-ad2b-46c2-b84c-2ccad32a9ad0)
