###v0.1:
 - [x] Basic user interface
 - [x] Refactor code for a convenient extension by modules
 - [x] Implement module (file launcher)
 - [x] Implement module (application launcher)
 - [x] Implement module (web-search)

###v0.2:
 - [x] Implement module (calculator)
 - [x] Implement module (bookmarks)

###v0.3:
 - [x] Implement serialization of indizes

###v0.4:
 - [x] Implement configurability of search algorithms.
 - [x] Implement search algorithms. (Prefixmatch any word)
 - [x] Implement search algorithms. (Fuzzy)

###v0.5:
 - [x] Add configuration widget to configure the modules
 - [x] Make UI customizable
 - [x] Provide proof-of-concept themes
 - [x] Make actions modifiable
 - [x] Show action modifications in the list

###v0.6:
 - [x] Make action modifications configurable
 - [x] Command history

###v0.7:
 - [x] Implement plugins and port the modules
 - [x] Ignore file (".albertignore")
 - [x] Actions

###v0.8:
 - [x] Triggers: Extensions can request to be the sole extension to be run
 - [x] Websearch: Order of fallbacks are now movable
 - [x] New extension: System control

###v0.9:
 - [x] QML frontend
 - [ ] Animate geometry changes

Fix stuff lost while porting:
- [ ] Detailsview with actions
- [ ] Actions
- [ ] Actionmodifier


Planned:
- [ ] Platform abstraction. Stacktrace
- [ ] Matchers. So that even non offline indexing extensions can match fuzzy. They should do scoring.
- [ ] Absrtract plugin architecture. Python, JS, executables (JSON). (#13)
- [ ] Multithreading
- [ ] Single instance. Closes #23
- [ ] Statistics gaining profiler.
- [ ] Mousemoveability (input box)
- [ ] Actioninterdependencies. E.g. open files with app actions
- [ ] Plugin Interdependencies. https://doc-snapshots.qt.io/qtcreator-extending/extensionsystem-pluginspec.html#details
- [ ] Hotkey refinement (XCB) - multiple independant hotkeys, qxtglobalshortcut,
- [ ] X11Extras. Drop them. Using completeley only XCB (http://xcb.freedesktop.org/)
- [ ] Find an idea on how to implement fancy submodules(ssh 'host', mail 'someone')
- [ ] Keep track of indizes using inotify

Planned extensions:
* Apps
* Files
* Bookmarks (Chrome, Firefox)
* Tracker for Sparql
* Ssh
* WebSearch
* Calc
* Terminal
* FileFinder
* Translate
* Contacts
* Blogs
* System
* Dict
* Thunderbird
* Google
* Rhythmbox