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

The extension must implement the following function:

```
void onApplicationStart()
{
    ...
}
```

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

### CustomGrammar

A custom grammar extension can be used to add custom grammars to Diamond.

The extension must implement the following function:

```
Grammar[char] createGrammars()
{
    ...
}
```

### PartParser

A part parser extension can be used to parse view parts.

The extension must implement the following function:

```
void parsePart(
  Part part,
  string viewName,
  ref string viewClassMembersGeneration,
  ref string viewConstructorGeneration,
  ref string viewModelGenerateGeneration,
  ref string viewCodeGeneration
)
{
    ...
}
```

### ViewExtension

View extensions can be used to extend the general view class.

The extension must implement the following mixin template:

```
mixin template extension()
{
    ....
}
```

### ControllerExtension

Controller extensions can be used to extend the general controller class.

The extension must implement the following mixin template:

```
mixin template extensions()
{
    ...
}
```

### HttpSettings

Http settings extensions can be used to extend the initial settings for Diamond.

The extension must implement the following function:

```
void handleSettings(HTTPServerSettings settings)
{
    ...
}

or

void handleSettings(ref HTTPServerSettings settings)
{
    ...
}
```

### HttpRequest

Http request extensions can be used to handle requests.

Essentially the extension is equivalent to the function used in web settings for "onBeforeRequest", except for that "onBeforeRequest" will respond with *badRequest* when returning false.

The extension must implement the following function:

```
bool handleRequest(HTTPServerRequest request, HTTPServerResponse response)
{
    ...
}
```

*Note: if the function returns true the request will be handled as normal.*

### HandleError

Handle error extensions can be used to handle errors when encountered.

The extension must implement the following function:

```
bool handleError(HTTPServerRequest request, HTTPServerResponse response, HTTPServerErrorInfo error)
{
    ...
}
```

*Note: If the function returns true the error will be handled normally.*

### StaticFiles

Static file extensions can be used to handle static file requests.

The extension must implement the following function:

```
bool handleStaticFile(HTTPServerRequest request, HTTPServerResponse response)
{
    ...
}
```

*Note: If the function returns true the static file request will be handled normally.*