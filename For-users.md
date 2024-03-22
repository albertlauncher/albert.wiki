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

### Launch albert with trigger

```bash
albert show "trigger "
```

will open the running instance and set a text. You can omit the quotation marks, but your shell may trim the spaces.
