# Building with gamepak

`gamepak` is the tool that turns a project into a package. Sunaba Studio uses it when you build; you can also run it yourself.

```
gamepak MyGame.sproj
```

Options:

| Option | Description |
|---|---|
| `-o <path>` | Where to write the package. Must come right after the `.sproj` path. Defaults to `bin/<name>.snb` (or `.slib`). |
| `-nmx` | Don't mark the package as executable. |
| `--markExecutable=<true\|false>` | Mark the package as executable or not. |

If `-o` names the wrong extension for the project type, gamepak corrects it and prints a warning.

## What it does

1. For a Haxe project, writes `build.hxml` and runs Haxe to compile your code to Lua.
2. Writes a zip file containing:
    - the main Lua file (`luabin`),
    - its source map, if `sourcemap` is on,
    - `types.xml`, if `apisymbols` is on,
    - everything in the assets folder, at the package root,
    - `header.json`.
3. Deletes the intermediate Lua, source map and `types.xml` files from the project folder.

## Package files

| Extension | Made from | Used for |
|---|---|---|
| `.snb` | `executable` and `minigame` projects | Games and apps that Sunaba Desktop runs |
| `.slib` | `library` and `plugin` projects | Asset and code libraries, editor plugins |

Both are zip files. `header.json` tells the engine how to start the package:

```json
{
    "name": "MyGame",
    "version": "1.0",
    "rootUrl": "app://",
    "luabin": "main.lua",
    "runtime": "haxe",
    "type": "executable"
}
```

`runtime` is `haxe` for Haxe projects and `sunaba-lua` for Lua projects.
