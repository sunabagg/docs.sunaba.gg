# Lua

A project can be written in Lua instead of Haxe. Set `"language": "lua"` in the [project file](../getting-started/project-file.md). There is nothing to compile: your scripts are packaged as they are.

## Project layout

A Lua project keeps its scripts in the assets folder:

```
MyGame/
├── MyGame.sproj
└── assets/
    ├── Main.lua      the app
    └── MyPlugin.lua  the editor plugin
```

```json
{
	"name": "MyGame",
	"version": "1.0",
	"type": "executable",
	"language": "lua",
	"rootUrl": "app://",
	"assetsdir": "assets",
	"luabin": "Main.lua",
	"pluginEntrypoint": "MyPlugin.lua"
}
```

`scriptdir`, `entrypoint`, `apisymbols`, `sourcemap`, `libraries` and `compilerFlags` are Haxe-only and can be left out.

## Classes

The Lua runtime gives you the same API as Haxe, with `require`, `class` and `func`:

```lua
local App = require("sunaba.App");

local Main = class("Main", App);

func(Main, "init", function(self)
	print("Hello, World!");
end)

Main.new();
```

- `require("sunaba.App")` loads an API class by its full Haxe name.
- `class(name, base)` declares a class that extends `base`.
- `func(class, name, fn)` defines or overrides a method. `self` is the first argument.
- `Main.new()` creates an instance, like `new Main()` in Haxe.

A plugin script returns its instance:

```lua
local Plugin = require("sunaba.studio.Plugin");

local MyPlugin = class("MyPlugin", Plugin);

func(MyPlugin, "init", function(self)
	print("Hello, MyPlugin!");
end)

return MyPlugin.new();
```

The rest of these docs uses Haxe for its examples. The classes and methods are the same in Lua; write them with the pattern above. Haxe-only features such as the `@:syncVar` and `@:command` [networking](../multiplayer/networking.md) annotations are compile-time macros and have no Lua equivalent.
