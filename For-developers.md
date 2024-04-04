# Useful debugging tips

```bash
# Enable all albert logs (incl debug)
QT_LOGGING_RULES='albert*=true' albert

# Log a particular plugin
QT_LOGGING_RULES='albert.python*=true' albert

# Be verbose
QT_LOGGING_RULES='*=true' albert

# Show plugin info
QT_DEBUG_PLUGINS=1 albert
```

# Best practices

## How to version plugins

If it has a public API `major.minor.patch` else `minor.patch`.
Increase major if the API breaks.
Increase minor if the API got some backward compatible additions or the user experiences noticable changes.
In all other cases increase patch.

## Avoiding name conflicts of extension identifiers

If your plugin provides multiple extensions it's a good idea to prepend the plugin id to the extension id to avoid name conflicts of extensions, e.g. `files.root_browser`. The root extension is fine to match the plugin id.
