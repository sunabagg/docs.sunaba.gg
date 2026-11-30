# File types

## Projects and packages

| Extension | What it is |
|---|---|
| `.sproj` | A [project file](../getting-started/project-file.md). |
| `.snb` | A built game or app (`executable` or `minigame`). A zip file. |
| `.slib` | A built library or editor plugin. A zip file. |
| `.stpz` | A project template, such as the ones Sunaba Studio ships with. A zip file of a project, with `$TEMPLATE` standing in for the project name. |
| `.spt` | A [publish template](../studio/publishing.md), which tells Sunaba Studio how to publish a project. |

## Scenes and entities

| Extension | What it is | Opens in |
|---|---|---|
| `.vscn` | A [scene](../scripting/scenes-and-prefabs.md#scenes) | Scene editor |
| `.vpfb` | A [prefab](../scripting/scenes-and-prefabs.md#prefabs) | Scene editor |
| `.smdl` | A model | Scene editor |
| `.map` | A Quake-format map, for example from TrenchBroom | Map editor |
| `.vmf` | A Valve-format map, for example from Hammer | Map editor |
| `.suml` | A UI layout | SUML editor |

## Characters

| Extension | What it is |
|---|---|
| `.vchr` | A character |
| `.vclt` | Clothing |
| `.vdrs` | A dress |
| `.vhw` | A hairstyle |

## Other assets

| Extension | What it is |
|---|---|
| `.smat` | A material |
| `.vanim` | An animation |
| `.vanimlib` | An animation library |
| `.vitm` | An item |
| `.vres`, `.vobj` | A saved resource or object |

Sunaba also loads common formats directly: images (`.png`, `.jpg`/`.jpeg`, `.webp`, `.bmp`, `.tga`, `.svg`, `.dds`, `.ktx`), audio (`.wav`, `.ogg`, `.mp3`) and scripts (`.hx`, `.lua`, `.js`, `.jsx`, `.mjs`).

Most Sunaba-specific files are JSON, written by a `ScriptableObject`'s `save()` and read by its `load()`.
