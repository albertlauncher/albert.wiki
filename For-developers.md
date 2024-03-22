# How to version plugins

If it has a public API `major.minor.patch` else `minor.patch`.
Increase major if the API breaks.
Increase minor if the API got some backward compatible additions or the user experiences noticable changes.
In all other cases increase patch.

# Useful debugging tips

```bash
# Enable all albert logs (incl debug)
QT_LOGGING_RULES='albert=true' albert

# Be extremely verbose
QT_LOGGING_RULES='*.debug=true' QT_DEBUG_PLUGINS=1 albert
```