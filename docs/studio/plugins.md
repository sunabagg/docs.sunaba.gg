# Editor plugins

Each project can extend Sunaba Studio with an **editor plugin**. The plugin is the class (Haxe) or script (Lua) named by `pluginEntrypoint` in the [project file](../getting-started/project-file.md). Sunaba Studio compiles and loads it for the open project.

```haxe
import sunaba.studio.Plugin;

class MyPlugin extends Plugin {
	public static function main() {
		new MyPlugin();
	}

	public override function init() {
		trace("Hello, Editor!");
	}

	public override function uninit() {
		// Clean up anything init() added.
	}
}
```

A Haxe plugin is compiled with `libsunaba`, `gamepak` and `sunaba-studio`, plus the project's own `libraries` and `compilerFlags`, so it can use your game's classes as well as the editor's. The compiled plugin goes in `.studio/plugin.lua`.

## Registering behaviors

Sunaba Studio's scene editor only offers the components it knows about. Register your own [behaviors](../scripting/entities-and-behaviors.md) so they can be added to entities and edited in the inspector:

```haxe
public override function init() {
	editor.pushBehaviorClass(Coin);
	editor.pushBehaviorClass(PlayerController);
}
```

## Adding to the editor

`editor` gives the plugin the running editor. Some of what it offers:

| Method | Description |
|---|---|
| `pushBehaviorClass(cls)` | Make a behavior available in the scene editor. |
| `addToolFunction(func, title, icon)` | Add an item to the Tools menu. Returns an index for `removeToolFunction`. |
| `addLeftSidebarChild(widget)` / `addRightSidebarChild(widget)` | Add a panel to a sidebar. |
| `addWorkspaceChild(widget)` | Open a tab in the central workspace. |
| `addDockChild(widget)` | Add a tab to the bottom dock. |

Panels are `sunaba.studio.EditorWidget`s. Passing an `EditorArea` (`leftSidebar`, `rightSidebar`, `workspace` or `dock`) to the constructor places the widget there for you; override `editorInit()` to build its contents.

```haxe
import sunaba.studio.Editor;
import sunaba.studio.EditorArea;
import sunaba.studio.EditorWidget;
import sunaba.ui.Label;

class NotesPanel extends EditorWidget {
	public override function editorInit() {
		var label = new Label();
		label.text = "Notes";
		addChild(label);
	}
}

// in MyPlugin.init():
new NotesPanel(editor, EditorArea.rightSidebar);
```

## Plugins on their own

A project with `"type": "plugin"` builds only its `pluginEntrypoint` into a `.slib`, to share an editor extension between projects.
