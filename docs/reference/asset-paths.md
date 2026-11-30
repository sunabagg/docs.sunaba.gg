# Asset paths

Sunaba finds files by URL-like paths with a scheme, such as `app://Player.vpfb`. Use these paths everywhere a file is loaded or saved: `Prefab.load`, `SceneFile.load`, `loadScene`, `App.global.io`, and so on.

| Scheme | Points to | Writable |
|---|---|---|
| `app://` | Your package's files: the contents of the project's assets folder. `assets/levels/One.vscn` is `app://levels/One.vscn`. Set by `rootUrl` in the project file. | No |
| `user://` | A folder for this app's saved data, such as settings and save games. Each app gets its own, named after the project's `name`. | Yes |
| `res://` | Files built into the engine, such as `res://Engine/Environments/new_environment.tres`. | No |
| `icons://` | The editor's icon set, in sizes such as `icons://16/Behavior.png` and `icons://64/Document.png`. | No |

A library loaded with `App.loadlib(path)` is mounted at the scheme its own `rootUrl` names; `loadlib` returns it.

Other schemes, such as `temp://`, `lightmaps://`, `debugger://` and `luart://`, are used by the engine itself.

## Reading and writing files

```haxe
var io = App.global.io;
if (io.fileExists("user://save.json")) {
	var text = io.loadText("user://save.json");
}
io.saveText("user://save.json", "{}");
```
