# Useful debugging tips

```
# Enable all albert logs (incl debug)
QT_LOGGING_RULES='albert=true' albert

# Be extremely verbose
QT_LOGGING_RULES='*.debug=true' QT_DEBUG_PLUGINS=1 albert
```