This is an unofficial place where users can add stuff like tips & tricks or workarounds for known issues:

### Launch Albert via single Super/Meta/Windows key: an easy workaround
This short tutorial explains how to to start Albert launcher with the Windows (aka Super, Super_L, Meta) key as you might be used to from your Windows, Gnome 3 or KDE experiences.

Without tinkering on the default key mapping of the given desktop environment (e.g. MATE or LXDE) the application  ksuperkey could be utilized for a sort of meta key mapping which offers the desired result on an easy way:

Hi there,
Due to the fact that I am used to start a launcher with the Windows (aka Super, Super_L, Meta) key from my habits on Windows 7 or KDE I wanted to have the same with Albert.

Without tinkering on the default key mapping of my desktop environment (e.g. MATE or LXDE) I use ksuperkey for a sort of meta key mapping which offers me the desired result on an easy way:

1. Read “[Who Says Penguins Can't Fly?](https://blog.hanschen.org/2015/08/26/ksuperkey-0-4-released/)”, an introduction to ksuperkey 0.4.

2. Install ksuperkey from a repo of your Linux distribution. For Ubuntu derivatives use [Eugene Mikhantiev Launchpad PPA for ksuperkey](https://launchpad.net/~mehanik/+archive/ubuntu/ksuperkey).

3. Note the actual key combo you use for launching Albert, example is “Alt_L+Space”.

4. Start ksuperkey with your Albert key combo as arguments in your terminal, example: “ksuperkey -e 'Super_L=Alt_L|space”. So you should be able to launch Albert with the single Windows key. Further information on this and the syntax used is explained in the [instructions page >> Change Mapping](http://kde-apps.org/content/show.php/ksuperkey?content=154569) . 

5. You may want to start kspuerkey with arguments automatically on the login to your session, so just add the command you used above , example “ksuperkey -e 'Super_L=Alt_L|space”, to the startup applications of your desktop environment.

Some remarks:
- Despite its name, ksuperkey works on non-KDE desktop environments like MATE, XFCE, LXDE, Unity, etc.
- For the German speaking audience, there is a good explanation of ksuperkey on the wiki of [ubuntuusers.de](https://wiki.ubuntuusers.de/KSuperkey/). 
- As for as as it could be observed ksuperkey does not interfere with any of the default key mapping of a desktop environment
