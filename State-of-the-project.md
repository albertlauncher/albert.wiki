## Roadmap
- [ ] [core] Platform abstraction. Stacktrace
- [ ] [core] Statistics gaining profiler.
- [ ] [core] Actioninterdependencies. E.g. open files with app actions
- [ ] [core] Plugin Interdependencies. https://doc-snapshots.qt.io/qtcreator-extending/extensionsystem-pluginspec.html#details
- [ ] [core] Hotkey refinement (XCB) - multiple independant hotkeys, qxtglobalshortcut,
- [ ] [core] X11Extras. Drop them. Using completeley only XCB (http://xcb.freedesktop.org/)
- [ ] [ext] Keep track of indizes using inotify
- [ ] [core] Abstract plugin architecture
- [ ] [core] Plain executable integration
- [ ] [core] Python integration (#13)

###v0.9:
- [ ] [core/ui/api] Actionmodifiers
- [ ] [util] Refine indexing and search. (Index, search, scoring, matchers)
- [ ] [core] Multithreading

###v0.8:
- [x] [core] Single instance
- [x] [api] Triggers: Extensions can request to be the sole extension to be run
- [x] [core/ui/api] Detailsview with actions
- [x] [core] Naive way to detect the major problem of #12
- [x] [core] New option (always on top)
- [x] [core] New option (hide on focus loss)
- [x] [core] New option (display icons)
- [x] [core] New option (display scrollbar)
- [x] [ui] Mousemoveability (input box)
- [x] [ui] Improve UX of settingswidget
- [x] [util] Custom icon lookup
- [x] [ext] New extension: system control
- [x] [ext] New extension: terminal
- [x] [ext] New option (group separators for calculator)
- [x] [ext] Websearch: Order of fallbacks are now movable

###v0.7:
 - [x] Implement plugins and port the modules
 - [x] Ignore file (".albertignore")
 - [x] Actions

###v0.6:
 - [x] Make action modifications configurable
 - [x] Command history

###v0.5:
 - [x] Add configuration widget to configure the modules
 - [x] Make UI customizable
 - [x] Provide proof-of-concept themes
 - [x] Make actions modifiable
 - [x] Show action modifications in the list

###v0.4:
 - [x] Implement configurability of search algorithms.
 - [x] Implement search algorithms. (Prefixmatch any word)
 - [x] Implement search algorithms. (Fuzzy)

###v0.3:
 - [x] Implement serialization of indizes

###v0.2:
 - [x] Implement module (calculator)
 - [x] Implement module (bookmarks)

###v0.1:
 - [x] Basic user interface
 - [x] Refactor code for a convenient extension by modules
 - [x] Implement module (file launcher)
 - [x] Implement module (application launcher)
 - [x] Implement module (web-search)

##Features blocked due to extenal forces

**Blocked due to major Qt/OpenGL problems:**
- [x] QML frontend
- [x] Animate geometry changes

##Planned extensions

- [x] Apps
- [x] Files
- [x] Bookmarks Chrome/Chromium
- [ ] Bookmarks Firefox
- [x] WebSearch
- [x] Calc
- [x] Terminal
- [x] System
- [ ] Tracker for Sparql
- [ ] Ssh
- [ ] FileFinder
- [ ] Translate
- [ ] Contacts
- [ ] Blogs
- [ ] Dict
- [ ] Thunderbird
- [ ] Google
- [ ] Rhythmbox
- [ ] Pass
- [ ] Remmina
- [ ] Unit converter




