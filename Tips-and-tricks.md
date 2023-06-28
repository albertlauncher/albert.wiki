## Linux

### Outsource hotkey handling

Some environments are problematic when it comes to hotkeys (Gnome, Wayland, etc…).  A generic solution is to let your desktop environment handle the hotkey registration. Bind the hotkey to the command you want it to run, e.g. 

```bash 
albert toggle
```

#### Improve hotkey performance

Note that this runs a new albert instance, which may take some time. Another approach is to pipe the command you want to send directly into the albert IPC socket using less heavy tools like netcat: 

```bash
echo -n toggle | nc -U $HOME/.cache/albert/ipc_socket  # before 0.21: $HOME/.cache/albert_socket
````

### Run albert with trigger

You can use the above to run albert with a trigger. Run

```bash
albert show "trigger "
```

You can omit the quotation marks, but your shell may trim the spaces.