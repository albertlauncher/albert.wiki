# Extending Albert

Albert has a flexible extension system, which provides users and developers with the ability to extend the functionality by creating *plugins*. These plugins can be used to provide several kinds of functionality by implementing given interfaces. An instance of such an interface is called an *extension*. A plugin can have several extensions. 

## How to extend albert?

Albert is written in C++ using the Qt framework. Since C++ knowledge is not that widespread and to make extension developers lifes easier Albert can be extended in several ways.

The native and primary way is to use C++/Qt to write a QPlugin. This gives you the performance of C++, access to several utility classes, and direct access to the application and Qt framework including the eventloop, which allows asynchronous operations. 

A simple and extremely flexible way to extend albert is to use executables. This is intended to give albert the ability to be scripted in *any* language that can be used to build executable files. However this approach is expensive in terms of resource consumption and has several restrictions.

All plugins have to provide an plugin specification that describes the plugin. This specification has to be in a JSON formatted file named *metadata.json*. 

should be placed in folder containing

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

### Extending Albert using native C++/Qt plugins
### Extending Albert using executables

Albert can be extended by placing an executable file


RExter
The 

Specification of communication protocol org.albert.extension.external.v1

Request | Response | Details
|---|---|---|
Request | Response | Details
Request | Response | Details
Request | Response | Details



// ========================================================================
//
// v1 comprises the following opcodes
//
// * METADATA
//   The application wants to get the metadata of the extenion. The metadata
//   shall be returned in the form of a JSON object. It should have the
//   following keys:
//
//    * iid (string, mandatory)
//    * id (string, mandatory)
//    * name (string, defaults to 'N/A')
//    * version (string, defaults to 'N/A')
//    * author (string, defaults to 'N/A')
//    * dependencies (array of strings, defaults to 'empty')
//    * providesMatches (bool, defaults to false)
//    * providesFallbacks (bool, defaults to false)
//    * runTriggeredOnly (bool, defaults to false)
//    * triggers (array of strings, defaults to 'empty')
//
//   The interface id 'iid' tells the application the type and version of the
//   communication protocol. If the iid is incompatible this extension will not
//   show up in the extensions list.
//   The id is an identifier. Each id will be loaded only once.
//   The remaining keys should be self explanatory.
//
// * NAME
//   A request for a pretty printed, optionally localized name.
//
// * INITIALIZE
//   A signal sent when the user loaded the extension.
//   Further the demand to check if the requirements for this extension are met.
//   Return an error message in case of errors. If the output is empty everything
//   is assumed to be fine. If this is not the case the extension will not be
//   enabled.
//
// * FINALIZE
//   A signal sent when the user unloaded the extension.
//
// * SESSIONSETUP
//   A signal sent when the user started a session.
//
// * SESSIONTEARDOWN
//   A signal sent when the user ended a session.
//
// * QUERY
//   The request to handle a query. The first argument after the OPCODE is the
//   query term. Return the results by a JSON array containing JSON objects
//   represeting the results. A result object has four values: its extension
//   wide unique id ('id':string), its name ('name':string), its description
//   ('description':string), its icon ('icon':string), which depends on the
//   platfrom to be a name or path, and a JSON array of JSON objects
//   ('actions':array) containing the actions for the item. An action object
//   contains the actions name ('name':string), the program to be runned
//   ('command':string) and an array of parameters ('arguments':array) that
//   should be passed to the program. An example:
//
//    [{
//      "id":"extension.wide.unique.id",
//      "name":"An Item",
//      "description":"Nice description.",
//      "iconpath":"/path/to/icon",
//      "actions":[{
//        "name":"Action name",
//        "command":"program",
//        "arguments":["-a", "-b"]
//      },{
//        ...
//      }]
//    },{
//     ...
//    }]
//
// * FALLBACKS
//
//   The request to provide fallbacks. The first argument after the OPCODE is
//   the query term.  Fallbacks are regular items but they have to be able to
//   handle _every_ query. The result format is the same as for the QUERY.






>TODO:
>###ECMA Sctipt / JavaScript
>###Python
>###Lua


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


