Ymir is a modular compiler. To be more precise, Ymir itself is not even really a compiler but rather a transpiler and actually Ymir itself only takes over the tasks of lexing and parsing. The end result is an Abstract Syntax Tree-like construct of JavaScript/TypeScript objects, which are then passed to a so-called "target plugins", which then take over the actual transpile task and bring this construct into its target form. This article will clarify how to write such a plugin, what to be aware of and how to use them in the end.

## Guidelines for the targets
This section sets out some guidelines intended for plugin developers when developing target language plugins. These guidelines are intended to keep the consistency of the generator the same across all target languages, so that switching to another language is easily possible without violating the semantics of the other target language plugins and creating a consistent image.

### 1. Handling of Header and Body Validation Inheritance
Ymir allows adding validations before the actual handlers are called. The Ymir definition language allows to define these validations in 2 different places: A router block or the route itself. The definition of these validations works with the "header" or respectively "body" keyword. If these validations are defined on the route itself, they are only valid for this one route. If a validation is made at the router above, these validations are inherited on the child routes and routers, and here there were to the development of Ymir 2 possibilities of the conversion. Possibility 1, which was not selected, was the general case, special case rule. Here the router describes the general case, which actually always occurs, except a route defines its special case, and thus overwrites the validations defined in the router. The 2nd possibility, which was taken afterwards, was the merging of the validations. If validations are defined on the router as well as on the route, then the union of the two validations must be true, so that a route can be called. This must be considered in the target language plugin!

### 2. Do not override edited code!
This is one of the most important principles of Ymir. Already in the planning of Ymir the concept of the definition language should be that we want to generate boilerplate code which, even if a company uses it and has to change it again later on, even though a lot has already been changed in the boilerplate code, that the changes adapt themselves as good as possible. This is what we call "code adaptation". This is implemented, for example, in the JavaScript module by splitting the routes into unimplemented base classes, which can then be overwritten by inheritance. If routes are changed now, then only the base class is changed, the child class changed by the company or by the developer and the production code changed with it remain untouched.

## Types for target plugins
When developing Target plugins, there are 2 different types of plugins: internal and external. Internal plugins are those that are written in TypeScript / Deno and are built into the compiler itself. Before that, they must be pushed to the main repository. External plugins, on the other hand, must be installed manually by the user, but have the advantage that they can be programmed in any language, as long as they run on the user's operating system. in the first section, we will only deal with the internal plugins, in the second we will go into the external plugins.

### Internal target plugins
Since internal target plugins live in the same project as the compiler, the main repository must be forced first. Then (if none exists yet) a folder for the target language must be created under `targets/<language>`. The TypeScript file for the target plugin is then placed in this folder. The name of the file should describe the framework that the target language uses to provide the REST interface. So for C# in ASP.NET for example you would have `targets/csharp/aspnet.ts`.
In the file itself then a class must be created, the name itself does not matter, but should be exported via the `export default` keyword standardized. The class must inherit from the class `PluginBase` whereby the method `compile(IPluginContext): void` must be overwritten. In addition, a getter for `targetFor(): string | undefined` must be implemented. The getter returns the name of the target language (which is then called in YmirScript by `target <name>`). Now the actual compile can be developed in the `compile` method. In the `context` parameter are all needed information like the topmost `ProjectNode` or the path to the output folder. 

#### Register the plugin
In order for Ymir to also recognize the target plugin, it must be stored as an instance in the cli.ts in the `compiler/` folder under `const plugins = [...]`.

#### Plugin configuration
If certain options can be chosen for the custom compiler, they can be declared in the ymir.json under the field "target". These are then automatically in the `context.config` property.

#### Error Handling
In order to indicate unexpected errors to the developer or to be able to display information in general, the `Logger` class can be used. It contains static method to output information. If a fatal error occurs during compilation, where the process should be terminated immediately, an `AbortError` can simply be thrown. Ymir catches this error in a higher level and aborts the process immediately with the `Aborting.` message.

### External target plugins
External target plugins can be written in any language, as mentioned earlier, but must be compiled into a format so that it can be executed via a simple command on the operating system. Ymir will start these plugins as a child process and wait until a successful status code is returned. If no successful status code is returned, the application is aborted and the error stream stderr is output. The external program is started with an argument. The argument contains a base64 encoded string which is a JSON representation of the following object:
```json
{
    "project": "ProjectNode",
    "config": {},
    "output": "some/path/"
}
```

The structure of the "ProjectNode" can be read here: https://github.com/ymirscript/ymir/blob/main/library/script/nodes.ts
For the "config" field see [Plugin configuration](#plugin-configuration).

The plugin should then compile the project node into its final form and save it to the output directory, exiting on success with status code 0.

#### How to use them?
Before such plugins can be used, they must be installed. There are 2 different methods. Method 1 would be the manual installation and method 2 the automatic. For the automatic method, a bit of preparatory work must be done by the developer of the plugin, for the manual method, only the plugin must be compiled into an executable form and made available. 

##### Method 1
Ymir does not create all the paths automatically (if this is the first time) when using the manual method. So to install a plugin manually you first have to open the path where Ymir manages the external plugins. To do this go to the appdata directory (win: $APPDATA; linux: $XDG_DATA_HOME or $HOME/.local/share; macos: $HOME/Library/Application Support) there into the ymir folder (all small; if not existing, create it) and create there both a "homes" folder and an ext_targets.json. In the "homes" folder, create additional folders for the respective target. In the target folders, there are all files that the executable file needs, as well as the executable itself. Then copy the path to the executable (the complete path) and paste it into "ext_targets.json". The file is basically just a JSON object (`{}`) where the key is the name of the target (which for the internal target plugin is `targetFor`) and the value is the path you just copied. With this the plugin is already installed. The next time you run the plugin, it will also be taken into account. Important: Internal plugins are ALWAYS preferred!

##### Method 2
The automatic method also requires the executable file to be hosted on some online file hoster. Here the executable file must be packed in a ZIP archive. Afterwards a "meta.json" must be provided somewhere in addition. The "meta.json" must contain the following object:

```json
{
    "name": "CSharp_ASPNET",
    "download": "https://some.org/file.zip",
    "executable": "compiler.exe"
}
```

The name must contain only alphanumeric characters or underscores. The "download" field must contain the link where the ZIP archive is located and the "executable" field must contain the name of the executable file.

If you want to install the plugin, you can simply use the command `ymir install [link to meta.json]`. With `ymir list` all installed plugins can be viewed and with `ymir remove [name]` a plugin can be uninstalled. 