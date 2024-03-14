Welcome to the albert wiki!

Everybody is welcome to improve this wiki, but keep it brief and technical. 

# Tips and Tricks

## Outsource hotkey handling

Some environments are problematic when it comes to hotkeys (Gnome, Wayland, etc…).  A generic solution is to let your desktop environment handle the hotkey registration. Bind the hotkey to the command you want it to run, e.g. 

```bash 
albert toggle
```

* [Gnome](https://help.gnome.org/users/gnome-help/stable/keyboard-shortcuts-set.html.en) 
* [KDE](https://docs.kde.org/stable5/en/khelpcenter/fundamentals/shortcuts.html) 

### Improve hotkey latency

Note that this runs a new albert instance, which may take some time. Another approach is to pipe the command you want to send directly into the albert IPC socket using less heavy tools like netcat: 

```bash
echo -n toggle | nc -U $HOME/.cache/albert/ipc_socket  # before 0.21: $HOME/.cache/albert_socket
````

### Run albert with trigger

```bash
albert show "trigger "
```

will open the running instance and set a text. You can omit the quotation marks, but your shell may trim the spaces.

## Useful debugging tips

```
# Enable all albert logs (incl debug)
QT_LOGGING_RULES='albert=true' albert

# Be extremely verbose
QT_LOGGING_RULES='*.debug=true' QT_DEBUG_PLUGINS=1 albert
```

## Other useful stuff

* [GitHub Release Stats](https://tooomm.github.io/github-release-stats/?username=albertlauncher&repository=albert)

[![Star History Chart](https://api.star-history.com/svg?repos=albertlauncher/albert,cerebroapp/cerebro,Ulauncher/Ulauncher&type=Date)](https://star-history.com/#albertlauncher/albert&cerebroapp/cerebro&Ulauncher/Ulauncher&Date)