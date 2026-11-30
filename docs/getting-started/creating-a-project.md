# Creating a project

A Sunaba game is a **project**: a folder with a `.sproj` project file, your scripts and your assets. Sunaba Studio builds the project into a single package file that Sunaba Desktop runs.

## Templates

Sunaba Studio ships with three project templates:

| Template | Language | What you get |
|---|---|---|
| Blank - Haxe | Haxe | An empty app and an empty editor plugin |
| Blank - Lua | Lua | The same, written in Lua |
| Minigame - Haxe | Haxe | A [minigame](../multiplayer/minigames.md) with rooms, a lobby and rounds |

Haxe is the main language: most of the engine API, the examples and these docs use it. See [Lua](../scripting/lua.md) for the differences when you pick Lua.

## Folder layout

A new Haxe project looks like this:

```
MyGame/
├── MyGame.sproj     the project file
├── assets/          scenes, prefabs, models, textures, sounds…
└── src/
    ├── Main.hx      the app's entry point
    └── MyPlugin.hx  the editor plugin's entry point
```

When the project is built, these also appear. Add them to `.gitignore`:

```
/.haxelib/*
/.studio/*
/bin/*
types.xml
```

- `bin/` holds the built package, for example `bin/MyGame.snb`.
- `.studio/` holds files Sunaba Studio generates, such as the compiled editor plugin.
- `build.hxml` is written by the build. You can keep it: it is handy for pointing a Haxe language server at the project.

## Your first script

`src/Main.hx` in a blank project is the whole app:

```haxe
package;

import sunaba.App;

class Main extends App {
	public static function main() {
		new Main();
	}

	public override function init() {
		Sys.println("Hello, World!");
	}
}
```

`main()` creates the app and `init()` runs once it is attached to the engine. See [Apps](../scripting/apps.md) for what to do next.

## Building and running

Build the project from Sunaba Studio, or from the command line with [gamepak](gamepak.md):

```
gamepak MyGame.sproj
```

The result, `bin/MyGame.snb`, is a zip file holding the compiled script, your assets and a `header.json`. Open it with Sunaba Desktop to play it.
