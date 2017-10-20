# Extensions

*Extenstions are available from version 2.1.1*

Extensions are used to hack the core of Diamond to implement different functionality that you normally wouldn't have available. They can also be used to introduce custom grammar, parsing etc.

To use extensions you must have an *extensions.config* file in your *config* folder.

Within the file you specify the extensions you wish to use.

Each line represents an extension entry with the format below:

```
ExtensionType|ExtensionName|ExtensionModule
```

* ExtensionType
  * The type of the extension.
* ExtensionName
  * The name of the extension. This name must be unique and cannot contain any symbols.
* ExtensionModule
  * The module of the extension.

To use an extension its module code must be compiled along with your project.

A simple way to use extensions is by adding them as dependencies in your *dub.json* or *dub.sdl*.

If you're developing an extension make sure that it's compiled with *targetType* -> *sourceLibrary*.

A list of official extensions and how to use them can be found here:

https://github.com/DiamondMVC/Diamond-Extensions

## Extension types

### ApplicationStart

An extension that runs during the start-up of a Diamond project. These extensions are not supported by stand-alone.

To implement an extension for *ApplicationStart* the extension module must implement a public function called *onApplicationStart* that takes no parameters.

Example:

```
module testextensions.appstarttest;

void onApplicationStart()
{
  import std.stdio;
  writeln("Hello World!");
}
```

And in *extensions.config*

```
ApplicationStart|appstarttest|testextensions.appstarttest
```

--- More information about extension types coming soon ---