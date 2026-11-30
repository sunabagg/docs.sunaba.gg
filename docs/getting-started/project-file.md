# The project file

Every project has one `.sproj` file at its root. It is JSON:

```json
{
    "name": "MyGame",
    "version": "1.0",
    "type": "executable",
    "language": "haxe",
    "rootUrl": "app://",
    "assetsdir": "assets",
    "scriptdir": "src",
    "apisymbols": false,
    "sourcemap": false,
    "entrypoint": "Main",
    "pluginEntrypoint": "MyPlugin",
    "luabin": "main.lua",
    "libraries": [],
    "compilerFlags": [
        "-D absolute-path"
    ]
}
```

## Fields

| Field | Type | Description |
|---|---|---|
| `name` | string | The project's name. It names the built package (`bin/<name>.snb`), the game window and the app's [`user://`](../reference/asset-paths.md) folder. |
| `version` | string | The project's version. |
| `type` | string | What the project builds. See [Project types](#project-types). |
| `language` | string | `haxe` or `lua`. |
| `rootUrl` | string | The path scheme the package's files are mounted at. Use `app://`. |
| `assetsdir` | string | The folder whose contents are packaged as assets. `assets/Coin.vpfb` becomes `app://Coin.vpfb`. |
| `scriptdir` | string | Haxe only: the folder that holds your `.hx` sources. |
| `entrypoint` | string | Haxe only: the class whose `main()` starts the app, usually `Main`. |
| `pluginEntrypoint` | string | The [editor plugin](../studio/plugins.md) entry point: a Haxe class name, or for Lua a file in the assets folder such as `MyPlugin.lua`. |
| `luabin` | string | The main Lua file. For Haxe, the file the compiler writes (`main.lua`). For Lua, your entry script in the assets folder (`Main.lua`). |
| `apisymbols` | bool | Haxe only: also package `types.xml`, a description of your classes. |
| `sourcemap` | bool | Haxe only: also package a source map, so errors and the debugger point at your `.hx` lines instead of the generated Lua. |
| `libraries` | string[] | Extra haxelib libraries to compile with. `libsunaba` is always included. |
| `compilerFlags` | string[] | Extra Haxe compiler arguments, one per entry. |

## Project types

| `type` | Builds | Notes |
|---|---|---|
| `executable` | `.snb` | A normal app. `Main` extends `App` (or `SimpleApp`). |
| `minigame` | `.snb` | A multiplayer [minigame](../multiplayer/minigames.md). `Main` extends `Minigame`. |
| `library` | `.slib` | A package of assets and code for other projects to load. |
| `plugin` | `.slib` | An editor plugin on its own. It is compiled from `pluginEntrypoint`. |

Sunaba Desktop only runs `executable` and `minigame` packages.

## How a Haxe project is compiled

For a Haxe project the build writes a `build.hxml` from the project file and runs Haxe with it. For the template above it is:

```
--class-path "src"
-main Main
--library libsunaba
-lua "main.lua"
-D lua-vanilla
-D absolute-path
```

Sunaba scripts always run as Lua: Haxe is compiled to Lua, and the Lua file is what goes into the package.
