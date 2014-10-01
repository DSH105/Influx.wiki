Taking inspiration from [CommandManager v2.0][1], Influx is most powerful in its use of variable-oriented annotated command handlers registered to a central `InfluxManager`. If you're already familiar with CommandManager, most of the following concepts will be similar. Variable definition and verification in particular was a major drawback to CommandManager. From the beginning, Influx was built to combat this.

# Overview

Before we get started, there are some basic concepts which you should familiarise yourself with:

### Managers
* `InfluxMapping` is a collection of all commands, their `Description`s, bindings and `CommandCallable`s. Generally these will be generated for you, unless you wish to dispatch commands manually through a `CommandCallable`.
* An `InfluxManager` is an extension of this mapping, providing the essential functions for a command to be dispatched. A manager is essential for registering commands through Influx. Various implementations of this class are available for you to make use of (e.g. `BukkitCommandManager` for use in a Bukkit plugin).
* Influx has built-in support for Bukkit and facilitates the creation of your own (which will be discussed in great depth throughout this wiki). The API also facilitates achieving the same native support in your own standalone application.

### Commands
* `CommandListener`s refer to a class in which a set of commands are contained. All classes that are to register commands *must* implement the `CommandListener` interface.
* Command handlers refer to each of the methods inside a `CommandListener`. Command handlers are identified by a `@Command` annotation (along with any other appropriate annotations listed below).
* A `Description` is a collection of command metadata: shortened, extended and usage specifications. `Description`s do not store information about how a command is executed.
* `Controller`s contain all available metadata for a command: a `Description`, `Syntax` and `CommandCallable`. The manager to which a command is registered generates this controller for you.
* Commands can be generated and registered to a manager using the `CommandBuilder`, which will be explored in greater depth later on. The builder works in a similar way to the StringBuilder, allowing fluid generation of a command.
* `CommandContext` is provided to every command handler when executed and must be defined as the first parameter in a command handler. This provides access to the command executed, the consumed arguments for each of the command parameters and the command sender.
* A `Responder` can be applied to a manager to provide responses for the range of command senders that the manager accepts. `Responder`s for a certain manager may not necessarily cover all sender types that are permitted to execute a command registered to a manager.
* A `Dispatcher` selects and executes commands via their respective handlers when input is provided or a command event is fired (for Bukkit managers). You are not required to create a new `Dispatcher`; instead they are provided through the manager.
* Managers utilised in Bukkit plugins are provided with a `Registry` to ensure that a Bukkit server is aware of commands registered with Influx and can call them appropriately. As with the `Dispatcher`, registries are provided through the manager and work right out of the box.
* Influx also provides an expandable system of help provision. Various `HelpProvider`s are available for you to choose from depending on your needs.
* `Converter`s provide an easy way for you to inject custom parameters into the bound parameters of your command handlers. `Converter`s and injected parameters will not be available if you decide to implement your commands through a `CommandCallable`.

### Syntax
* A `Syntax` is a composition of `Parameter`s in a specific order:
    * `Parameter`s represent a literal collection of characters (e.g. `hello` or `help`)
    * `Variable`s are an extension of such parameters, and instead are placeholders for content (e.g. `<index>` or `<var>`). The value of these variables may change throughout an execution of a command. `Variable`s can also be verified through use of regular expressions.
    * A `ContextualVariable` is essentially a variable that has been consumed by a certain set of arguments. This type of variable is available within a `CommandContext`.
* Syntax is explored in greater depth later on.

These terms will be mentioned and referred to throughout this wiki.

# Annotations

Influx is primarily centred on variable-based syntax definition through a set of annotations. The following annotations will be referred to and explained further throughout this wiki:
* `@Accept` - Defines the number of arguments a certain variable accepts.
* `@Authorize` - Restricts certain senders (without the defined permissions) from using commands.
* `@Bind` - Binds a method parameter to a variable defined in the command syntax. Required for parametric injection.
* `@Command` - Identifies a certain method as a command handler.
* `@Convert` - Specifies a `Converter` for providing a custom parameter in a command handler.
* `@Default` - Specifies a default value for optional variables.
* `@Nest` - Identifies a `CommandListener` as a nest under which a group of commands are registered under a common set of parent commands.
* `@Nested` - Nests a particular command handler under a set of parent commands.
* `@Priority` - Defines the priority of a command handler. Note: Higher priority commands will **always** be executed before those with a lower priority. `NORMAL` is the default for all command handlers.
* `@Verify` - Defines a valid regular expression used to verify that a variable accepts a certain input.

[1]: https://github.com/DSH105/CommandManager/