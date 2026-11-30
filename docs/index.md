# Home
Welcome to the official docs for Sunaba, a 3D game creation system for making and playing singleplayer and multiplayer games, in first and third person, centered on User Generated Content. Currently in development.

!!! note
    Sunaba is still in development. APIs and file formats described here can change between versions. These pages describe libsunaba 0.7.37.

## What's in these docs

**Getting started**

- [Creating a project](getting-started/creating-a-project.md): project templates, the folder layout and your first script.
- [The project file](getting-started/project-file.md): every field in a `.sproj` file.
- [Building with gamepak](getting-started/gamepak.md): turning a project into a `.snb` or `.slib` package.

**Scripting**

- [Apps](scripting/apps.md): the entry point of every Sunaba game.
- [Entities and behaviors](scripting/entities-and-behaviors.md): how a game world is put together, and the behavior lifecycle.
- [Scenes and prefabs](scripting/scenes-and-prefabs.md): saving and loading entities.
- [Lua](scripting/lua.md): writing a project in Lua instead of Haxe.

**Multiplayer**

- [Networking](multiplayer/networking.md): `NetworkBehavior`, sync vars, commands and RPCs.
- [Minigames](multiplayer/minigames.md): rooms, lobbies, rounds and scores, built in.

**Sunaba Studio**

- [Editor plugins](studio/plugins.md): extending Sunaba Studio from your project.
- [Publishing](studio/publishing.md): publish templates for single-file, Windows, Linux, web and Steam Workshop builds.

**Reference**

- [Asset paths](reference/asset-paths.md): `app://`, `res://` and the other path schemes.
- [File types](reference/file-types.md): the file extensions Sunaba uses.
