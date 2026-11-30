# Entities and behaviors

A Sunaba world is made of **entities**. An entity has a name, child entities and a list of **behaviors** (components). Behaviors hold the data and the code: an entity on its own does nothing.

```
SceneRoot
└── Entity "Player"
    ├── Entity3D          position, rotation, scale
    ├── PlayerController  your code
    └── Entity "Camera"
        └── ...
```

`sunaba.base3d.Entity3D` gives an entity a place in the 3D world. Most entities have one.

## Writing a behavior

Extend `sunaba.Behavior` and override the callbacks you need:

```haxe
package;

import sunaba.Behavior;
import sunaba.Key;
import sunaba.base3d.Entity3D;
import sunaba.core.Vector3;
import sunaba.input.InputService;

class Mover extends Behavior {
	var speed: Float;
	var transform: Entity3D;

	public override function onInit() {
		speed = 4.0;
	}

	public override function onStart() {
		transform = getComponent(Entity3D);
	}

	public override function onUpdate(deltaTime: Float) {
		if (InputService.isKeyPressed(Key.w)) {
			var p = transform.position;
			transform.position = new Vector3(p.x, p.y, p.z - speed * deltaTime);
		}
	}
}
```

!!! warning "Set defaults in `onInit`, not in the constructor"
    Behaviors are created without running their constructor, so field initializers such as `var speed = 4.0;` do not run. Give fields their starting values in `onInit()`.

## Lifecycle

| Callback | When it runs |
|---|---|
| `onInit()` | As soon as the behavior is added to an entity. |
| `onEnterTree()` | When the entity enters a scene, or straight after `onInit` if it already has. |
| `onStart()` | When the scene starts, or straight away if it already has. |
| `onUpdate(deltaTime)` | Every frame. |
| `onPhysicsUpdate(deltaTime)` | Every physics tick. |
| `onEditorUpdate(deltaTime)` | Every frame while the scene is open in Sunaba Studio. |
| `onInput(event)` | For every input event. |
| `onUnhandledInput(event)` | For input events nothing else handled. |
| `onUnhandledKeyInput(event)` | For unhandled key events. |
| `onShortcutInput(event)` | For shortcut events. |
| `onExitTree()` | When the entity leaves the scene, or the behavior is removed. |
| `onEnd()` | When the behavior is removed. |

## Working with components

From an entity, or from inside a behavior (which forwards to its entity):

```haxe
var transform = entity.addComponent(Entity3D);
var mover = entity.getComponent(Mover);   // null if there is none
entity.removeComponent(Mover);
```

`getComponent` matches the exact class: asking for a base class does not find a subclass.

A behavior can reach its `entity` and the entity's `scene`.

## Building entities in code

```haxe
var player = new Entity();
player.name = "Player";
player.addComponent(Entity3D).position = new Vector3(0, 1, 0);
player.addComponent(Mover);
scene.addEntity(player);
```

- `entity.addChild(child)` and `removeChild(child)` build a hierarchy.
- `scene.find("Player")` and `entity.find("Camera")` look entities up by name; use `/` for nested paths.
- `entity.destroy()` removes an entity for good.

## Properties in the editor and in files

Sunaba Studio's inspector, scene files and prefabs all read and write a behavior through two methods: `getData()` returns its properties as a `Dictionary`, and `setData()` applies them. Override both to make a property editable and saved:

```haxe
public override function getData(): Dictionary {
	var data = super.getData();
	data.set("Speed", speed);
	return data;
}

public override function setData(data: Dictionary) {
	super.setData(data);
	speed = data.get("Speed");
}
```

The key is the label shown in the inspector. `Behavior` also has helpers for values that need more than a plain field:

| Helper | Description |
|---|---|
| `setProperty` / `getProperty` | Any `Variant`, such as a `Vector3`. |
| `setResourceProperty` / `getResourceProperty` | A resource, such as a material. |
| `setObjectProperty` / `getObjectProperty` | A `ScriptableObject`. |
| `catagory()` | A heading that groups the properties after it. |
| `addButton(data, label, methodName)` | A button that calls one of your methods. |
| `optionMenu(options, value)` | A drop-down choice. |

To make a behavior show up in Sunaba Studio's list of components, register it from your [editor plugin](../studio/plugins.md).
