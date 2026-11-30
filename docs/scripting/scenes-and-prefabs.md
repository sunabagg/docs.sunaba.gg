# Scenes and prefabs

## Scenes

A **scene** (`SceneRoot`) holds the top-level entities of a level and drives their [lifecycle](entities-and-behaviors.md#lifecycle). Scenes are saved as `.vscn` files, usually made in Sunaba Studio's scene editor.

```haxe
var sceneFile = new SceneFile();
sceneFile.load("app://BasicScene.vscn");
var scene = sceneFile.instance();
rootNode.addChild(scene);
```

To save a scene you built or changed:

```haxe
var sceneFile = SceneFile.create(scene);
sceneFile.save("user://saved.vscn");
```

Entities with `hidden = true` are left out when a scene is saved.

A `SceneRoot` has:

| Member | Description |
|---|---|
| `addEntity(entity)` / `removeEntity(entity)` | Add or remove a top-level entity. |
| `find(path)` | Find an entity by name or `/`-separated path. |
| `getEntityCount()` / `getEntity(index)` | Walk the top-level entities. |
| `findByNode(node)` | The entity that owns an engine node. |
| `destroy()` | Free the scene and everything in it. |

## Prefabs

A **prefab** (`.vpfb`) is a saved entity with its components and children, ready to be placed many times.

```haxe
var prefab = new Prefab();
prefab.load("app://Player.vpfb");
var player = prefab.instance();
player.getComponent(Entity3D).position = new Vector3(0, 1, 0);
scene.addEntity(player);
```

To save an entity as a prefab:

```haxe
var prefab = Prefab.create(entity, "app://Player.vpfb");
prefab.save();
```

A prefab instance remembers where it came from (`entity.prefabPath`, `entity.isPrefab()`). When a scene containing it is saved, the scene stores the prefab's path and the current values of the instance's components, not a full copy of the entity. When the scene loads, the prefab is instanced from its file and those saved values are applied on top. Children, and components added to the prefab later, come from the prefab file.

!!! note
    A class named in a prefab or scene has to be compiled into your app. If nothing in your code refers to it, Haxe can leave it out. Refer to it somewhere, for example `static var behaviors: Array<Dynamic> = [PlayerController, Coin];`.

## File format

Scene and prefab files are JSON. Each component is stored as its class name and the dictionary its `getData()` returned:

```json
{
	"classType": "sunaba.Prefab",
	"name": "Coin",
	"path": "app://Coin.vpfb",
	"children": [],
	"components": [
		{
			"type": "sunaba.base3d.Entity3D",
			"data": {
				"position": { "type": 9, "value": [0.0, 0.0, 0.0] }
			}
		},
		{
			"type": "arena.Coin",
			"data": {}
		}
	]
}
```
