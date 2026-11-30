# Publishing

Sunaba Studio publishes a project through **publish templates**. Each template describes one way of shipping the project: a single package file, a standalone Windows or Linux build, a web build, or a Steam Workshop upload. A project can have as many templates as you like, for example one Windows build for x86_64 and another for arm64.

## The Publish window

Press **Publish** in the toolbar to open the Publish window.

- **Add** (the menu button) creates a template of the chosen kind.
- The list on the left shows the project's templates. Select one to edit its settings on the right.
- **Remove** deletes the selected template.
- **Publish** runs the selected template. A progress window shows how far it has got.

Templates are saved as `.spt` files in the project's `templates/` folder, one per template, named after the template: `templates/windows.spt`. Commit them with the project so everyone publishes the same way. If you add a second template of the same kind, it gets a number on the end of its name (`windows-1`).

An `.spt` file is JSON:

```json
{
	"class": "sunaba.studio.publishing.SingleFilePublishTemplate",
	"classType": "sunaba.studio.publishing.SingleFilePublishTemplate",
	"name": "single-file",
	"path": "templates://single-file.spt"
}
```

`class` picks the kind of template, `name` is the name shown in the list, and any other fields are that template's settings.

## Built-in templates

Unless a template says otherwise, its file dialog opens in `bin/<template name>/` inside the project folder.

### Single file

Builds the project with [gamepak](../getting-started/gamepak.md) and saves one package: a `.snb` for `executable` and `minigame` projects, or a `.slib` for `library` and `plugin` projects. Open the `.snb` with Sunaba Desktop to play it. This works for every project type.

### Windows and Linux

A standalone build that runs without Sunaba Desktop installed. Only `executable` and `minigame` projects can be published this way.

| Setting | Values |
|---|---|
| `cpuArchitecture` | `x86_64` or `arm64` |

You choose where to save the program (`.exe` on Windows, `.elf` on Linux). Its folder then holds:

- the Sunaba player, renamed after the file you chose, with its `.pck` (and on Windows a `.console.exe` that shows a console window),
- your project as `boot.snb`, inside the player's data folder,
- the libraries the game needs, in a `lib/` folder inside the data folder: the standard libraries (`basechar`, `basegp`, `basesfx`, `icons`, `blockout`), `luart` for Lua projects, and every `.slib` in the project's own `lib/` folder.

### Web

A build that runs in a web browser. You choose an output folder; anything already in it is deleted first. The folder then holds:

- the web player,
- your project as `<name>.snb` (or `.slib`),
- a `libraries/` folder with the same libraries as a standalone build,
- `config.json`, which tells the web player what to load:

```json
{
	"executable": "MyGame",
	"libraries": ["basechar", "basegp", "basesfx", "icons", "blockout"]
}
```

Upload the folder to any static web host.

### Steam Workshop

Uploads the project to the Steam Workshop. It only appears in the Add menu when Sunaba Studio is running with Steam.

| Setting | Description |
|---|---|
| `title` | The Workshop item's title. If left empty, the project's `name` is used. |
| `description` | The Workshop item's description. |
| `workshopId` | The Workshop item to update. Leave it empty the first time: after the first upload it is filled in and saved, so later publishes update the same item. |

The project is built into `bin/workshop/` (as `boot.snb`, `plugin.slib` or `library.slib`, depending on the project type) and that folder is uploaded. The result is printed to the console.

## Bundling your own libraries

To ship extra `.slib` libraries with a Windows, Linux or web build, put them in a `lib/` folder at the project root. Every `.slib` in it is copied into the build.

## Writing a publish template

A project's [editor plugin](plugins.md) can add its own kind of template. Extend `sunaba.studio.publishing.PublishTemplate`, or `StandalonePublishTemplate` to get a file dialog that starts in the template's `bin/` folder:

```haxe
import sunaba.FileDialogMode;
import sunaba.core.Dictionary;
import sunaba.studio.publishing.StandalonePublishTemplate;

class ZipPublishTemplate extends StandalonePublishTemplate {
	var note: String;

	// Set defaults here. `name` becomes the template's file name.
	public override function onInit() {
		name = "zip";
		note = "";
	}

	// Shown in the Add menu.
	public override function getTemplateName(): String {
		return "My zip build";
	}

	// Settings shown in the Publish window and saved in the .spt file.
	public override function getData(): Dictionary {
		var data = super.getData();
		setProperty(data, "note", note);
		return data;
	}

	public override function setData(data: Dictionary) {
		super.setData(data);
		note = getProperty(data, "note");
	}

	// Runs when Publish is pressed.
	public override function onPublish(setSteps: Int->Void, increment: ()->Void) {
		var path = openPublishFileDialog(FileDialogMode.saveFile, ".snb");
		// Builds the project into a package at `path`, updating the progress bar.
		publishFile(path, setSteps, increment);
		// ...then do whatever else this template is for.
	}
}
```

Register it in the plugin's `init()`:

```haxe
editor.publisher.templateClasses.push(ZipPublishTemplate);
```

| Member | Description |
|---|---|
| `name` | The template's name, and the name of its `.spt` file. |
| `editor` | The running editor. `editor.projectFile` is the parsed project file. |
| `onInit()` | Set defaults. Runs when the template is created. |
| `getTemplateName()` | The label in the Add menu. |
| `getIcon()` | The icon in the Add menu and the template list. |
| `getData()` / `setData(data)` | Read and write the template's settings. The same helpers as [behavior properties](../scripting/entities-and-behaviors.md#properties-in-the-editor-and-in-files) work here, including `optionMenu`. |
| `onPublish(setSteps, increment)` | Do the publishing. Call `setSteps(n)` with the number of steps, and `increment()` after each one, to drive the progress bar. |
| `publishFile(path, setSteps, increment)` | Build the project and save the package at `path`. |
| `openPublishFileDialog(mode, extension)` | `StandalonePublishTemplate` only. Ask where to save (`FileDialogMode.saveFile`, with an extension such as `".snb"`) or which folder to use (`FileDialogMode.openDir`), and return the chosen path. |

!!! warning
    Sunaba Studio creates templates itself, passing the editor to the constructor. Don't give your template a constructor with different arguments; set defaults in `onInit()` instead.
