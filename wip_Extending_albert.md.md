# Extending Albert

Albert has a flexible extension system, which provides users and developers with the ability to extend the functionality by creating *plugins*. These plugins can be used to provide several kinds of functionality by implementing given interfaces. An instance of such an interface is called an *extension*. A plugin can have several extensions. 

## How to extend albert?

Albert is written in C++ using the Qt framework. Since C++ knowledge is not that widespread and to make extension developers lifes easier Albert can be extended in several ways.

The native and primary way is to use C++/Qt to write a QPlugin. This gives you the performance of C++, access to several utility classes, and direct access to the application and Qt framework including the eventloop, which allows asynchronous operations. 

A simple and extremely flexible way to extend albert is to use executables. This makes writing plugins less complicated and and accesible to a broader community, since *any* language that can be used to build executable files can be used. However this approach is expensive in terms of resource consumption and has several restrictions a developer should be aware of.

All plugins have to provide a plugin specification and have to reside in a dedicated directory following a compulsory layout.

> TODO: References

### Extending Albert using native C++/Qt libraries
>TODO

### Extending Albert using executables

Albert can be extended using executables that have to adhere to a paticular commuication protocol. The core application triggers a plugin by running it with an OPCODE. The OPCODE is always the first positional argument and may be followed by further arguments which the operation defined by OPCODE requires. If the operation needs to send back information it can print it to stdout. The core application will then try to parse it according to the specifications defined in the communications protocol.

However this extensions are separate executables which has several implications a developer should be aware of:
* Executable plugins are run and are intended to terminate. This means all  state has to written to files. Tip: use tmpfs.
* An extension is a separate process and therefore has no access to core components.
* The communication is synchronous and the runtime capped by the core application.

#### Specification of communication protocol

##### INITIALIZE
This message is sent when the plugin has been loaded. The plugin is assumed to initialize itself and check for dependencies. If the output is empty everything is assumed to be fine. If not the plugin will not be enabled and the return message will be interpreted as error string.
##### FINALIZE
A signal sent when the plugin is about to be unloaded. The plugin is assumed to finalize itself, e.g. moving volatile state from tmpfs to the disk. 
##### SESSIONSETUP
Sent when the user started a session.
##### SESSIONTEARDOWN
Sent when the user ended a session.
##### QUERY
The request to handle a query. The first argument after the OPCODE is the query term. Return the results by a JSON array containing JSON objects represeting the results. A result object has four values: `id`, `name`, `decription`, `iconpath` and `actions`.
- `id` is the extension wide unique id of the result
- `name` is the name of the result
- `description` is the description of the result
- `icon` is the icon of the result, which depends on the platfrom to be a name or path
- `actions` is a JSON array of JSON objects containing the actions for the item.

An JSON object representing an action action has to contain the following values: `name`, `command` and `arguments`.

- `name` is the actions name
- `command` is the program to be runned
- `arguments` is an array of parameters that should be passed to the program.

Note: Using `$0` as command can effectively be used to install callbacks.

An example:
```
[{
  "id":"extension.wide.unique.id",
  "name":"An Item",
  "description":"Nice description.",
  "iconpath":"/path/to/icon",
  "actions":[{
    "name":"Action name",
    "command":"program",
    "arguments":["-a"]
  },{
    "name":"Another action name",
    "command":"another_program",
    "arguments":["--name", "value"]
  }]
}]
```

### Extending Albert using JavaScript modules
>TODO

### Extending Albert using Python modules
>TODO

### Extending Albert using Lua modules
>TODO


## The plugin specification

The plugin specification is a mandatory file that has to be shipped with a plugin. Its content is *JSON* formatted and its name has to be *metadata.json*. Its fields give the application information about the plugin without having to load the plugin.

Currently the plugin specification supports the following keys: `id`, `name`, `version`, `platforms`, `authors` and `dependencies`.
- `id` is the unique identifier of the app. A plugin will not be loaded if its id has been registered already by an other plugin.
- `name` is the pretty printed name of the plugin.
- `version` is, well, the version of the plugin.
- `platform` is an array that contains the platforms this plugin is written for.
- `authors` is an array of names of the developers of this plugin.
- `dependencies` is an array of dependencies of this plugin. These dependencies are mandatory for the plugin but optional for the application. The user is responsible to install them.

The different types of plugins may introduce additional keys. Check the related sections.
A plugin specification could look like the following:

```
{
    "id" :              "org.albert.extension.bookmarks",
    "name" :            "Bookmarks",
    "version" :         "1.1",
    "platforms" :       ["Linux", "Mac", "Windows"],
    "authors" :         ["Manuel Schneider"],
    "dependencies" :    []
}
```


## Plugin deployment

Plugin lookup is done in several places depending on the platform. The application data location](http://doc.qt.io/qt-5/qstandardpaths.html)



hould be placed in folder containing

```
$AppLocalDataDirs/albert
└── plugins
    ├── native
    │   ├── plugin1
    │   │   ├── metadata.json
    │   │   └── libplugin1.so
    │   ...
    ├── executable
    │   ├── plugin2
    │   │   ├── metadata.json
    │   │   └── randomExecutable.sh
    │   ...
    ├── python
    │   ├── plugin3
    │   │   ├── metadata.json
    │   │   └── randomPythonModule.py
    │   ...
    └── js
        ├── plugin4
        │   ├── metadata.json
        │   └── randomJsModule.js
        ...
```


>TODO: JavaScript, Python, Lua.




