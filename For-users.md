# Outsource hotkey handling

Some environments are problematic when it comes to hotkeys (Gnome, Wayland, etc…).  A generic solution is to let your desktop environment handle the hotkey registration. Bind the hotkey to the command you want it to run, e.g. 

```bash 
albert toggle
```

Note that this runs a new albert instance, which is relatively heavy. Another approach is to pipe the command you want to send directly into the albert IPC socket `$HOME/.cache/albert/ipc_socket` (before v0.21: `$HOME/.cache/albert_socket`) using less heavy tools like netcat: 

```bash
# Using netcat-openbsd
echo -n toggle | nc -U $HOME/.cache/albert/ipc_socket

# Using socat
echo -n toggle | socat - $HOME/.cache/albert/ipc_socket
```

Note that you have to explicitly invoke a shell if your desktop environment does not do this for you (Gnome!):

```bash
sh -c "echo -n toggle | socat - $HOME/.cache/albert/ipc_socket"
```

* [Gnome keyboard shortcuts manual](https://help.gnome.org/users/gnome-help/stable/keyboard-shortcuts-set.html.en) 
* [KDE keyboard shortcuts manual](https://docs.kde.org/stable5/en/khelpcenter/fundamentals/shortcuts.html) 

# Launch albert with trigger

```bash
albert show "trigger "
```

will open the running instance and set a text. You can omit the quotation marks, but your shell may trim the spaces.


