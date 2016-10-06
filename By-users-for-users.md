This is an unofficial place where users can add stuff like tips & tricks or workarounds for known issues:

# Launch Albert via any key combination including Super/Meta/Windows Key+another button

For users coming from Mac launchers, a common way to launch keyboard launchers is by using Super/Command/Meta/Windows+ Space.  Unfortunately, Albert will not allow you to launch with this key combination.  The easiest way to deal with these and similar binding problems is by setting up a shortcut through your desktop environment/window manager.  

Users should set keyboard shortcuts to the command "albert show"

For instance, in i3wm with the Super key set as the mod:

    bindsym $mod+space exec --no-startup-id albert show

Similar shortcut keys can be set in the keyboard shortcut menus of the major DE, such as KDE, MATE, XFCE, Gnome, etc.

# Launch Albert via single Super/Meta/Windows key: an easy workaround

This short tutorial explains how to start Albert launcher with the Windows (aka Super, Super_L, Meta) key as you might be used to from your Windows, Gnome 3 or KDE experiences.

The purpose:
* having Albert launched with just one key: the Super/Meta/Windows key
* no tinkering in the default key mapping of the desktop environment (e.g. MATE, LXDE, KDE, etc.)
* easy to apply and use even for not so tech savvy users 

Without tinkering on the default key mapping of the given desktop environment  the application  ksuperkey could be utilized for a sort of meta key mapping which offers the desired result on an easy way:

1. Read “[Who Says Penguins Can't Fly?](https://blog.hanschen.org/2015/08/26/ksuperkey-0-4-released/)”, an introduction to ksuperkey 0.4.

2. Install ksuperkey from a repo of your Linux distribution. For Ubuntu derivatives use [Eugene Mikhantiev Launchpad PPA for ksuperkey](https://launchpad.net/~mehanik/+archive/ubuntu/ksuperkey).

3. Note the actual key combo you use for launching Albert, example is “Alt_L+Space”.

4. Start ksuperkey with your Albert key combo as arguments in your terminal, example: “ksuperkey -e 'Super_L=Alt_L|space'”. So you should be able to launch Albert with the single Windows key. Further information on this and the syntax used is explained in the [instructions page >> Change Mapping](http://kde-apps.org/content/show.php/ksuperkey?content=154569) . 

5. You may want to start kspuerkey with arguments automatically on the login to your session, so just add the command you used above , example “ksuperkey -e 'Super_L=Alt_L|space'”, to the startup applications of your desktop environment.

Some remarks:
- Despite its name, ksuperkey works on non-KDE desktop environments like MATE, XFCE, LXDE, Unity, etc..
- For the German speaking audience, there is a good explanation of ksuperkey on the wiki of [ubuntuusers.de](https://wiki.ubuntuusers.de/KSuperkey/). 
- As far as observed ksuperkey does not interfere with any of the default key mapping of a desktop environment.

####### Tutorial last edited on 8th of July, 2016.

# Create Python Plugins

Since the external extension interface we can make any executable an extension. But it has to follow a protocol which makes it impossible to store variables between `setupSession` and `query`.

For Python I, idkCpp, have implemented a little adapter and wrapper.
Say you program an extension that looks like [this](https://github.com/idkCpp/albert/blob/external_python/src/external/Test.py) and want to run it like a normal extension.

Do the following:
* Download the [pyAdapter.py](https://github.com/idkCpp/albert/blob/external_python/src/external/pyAdapter.py)
* Make and adjust the `ctrl` and `cmd` paths for IPC FIFOs.
* Download the [ExtensionWrapper.py](https://github.com/idkCpp/albert/blob/external_python/src/external/ExtensionWrapper.py)
* Make everything executable
* Execute the wrapper with the following arguments `<module> <cmd pipe> <control pipe>`
* Move the adapter into your `external/` directory.

This should work.
Now the wrapper runs as standalone program and gets the requests via the pipes.