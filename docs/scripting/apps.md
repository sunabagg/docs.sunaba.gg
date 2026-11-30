# Apps

Every Sunaba game starts with an **app**: the class named by `entrypoint` in the [project file](../getting-started/project-file.md). Its static `main()` creates it, and the engine then calls `init()`.

```haxe
import sunaba.App;

class Main extends App {
	public static function main() {
		new Main();
	}

	public override function init() {
		// Build your game here.
	}
}
```

If `init()` throws, the error and its stack are logged instead of crashing the player.

## Which class to extend

| Class | Use it for |
|---|---|
| `sunaba.App` | Full control. You build the node tree yourself under `rootNode`. |
| `sunaba.SimpleApp` | Games made of scenes. Adds `loadScene` and `loadMapAsScene`. |
| `sunaba.Minigame` | Multiplayer minigames. See [Minigames](../multiplayer/minigames.md). |

## What an app has

| Member | Description |
|---|---|
| `App.global` | The running app. |
| `rootNode` | The engine node your app lives under. Add scenes and nodes here. |
| `io` | The app's `IoManager`, for reading and writing files by [path](../reference/asset-paths.md). |
| `App.exit(code)` | Quit the app. |
| `App.loadlib(path)` | Load a `.slib` library and return the path scheme its files are mounted at. Throws if it cannot. |

## Loading a scene

With `SimpleApp`, loading a level is one call. The previous scene, if any, is destroyed first.

```haxe
import sunaba.SimpleApp;

class Main extends SimpleApp {
	public static function main() {
		new Main();
	}

	public override function init() {
		loadScene("app://BasicScene.vscn");
	}
}
```

`loadMapAsScene("app://level.map")` does the same for a `.map` or `.vmf` map file. The loaded scene is in `scene`.

With plain `App`, load and add the scene yourself:

```haxe
var sceneFile = new SceneFile();
sceneFile.load("app://BasicScene.vscn");
var scene = sceneFile.instance();
rootNode.addChild(scene);
```

See [Scenes and prefabs](scenes-and-prefabs.md).
