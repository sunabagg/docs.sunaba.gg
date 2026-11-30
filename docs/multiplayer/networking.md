# Networking

`sunaba.multiplayer` is Sunaba's networking layer. It is server-authoritative: one peer is the **server**, the others are **clients**, and a **host** is a server that is also playing as a client.

If you are making a party game with rounds and scores, start with [Minigames](minigames.md): it sets up the server, the room and the players for you, and you only write the parts on this page that are specific to your game.

## The pieces

| Class | What it does |
|---|---|
| `NetworkManager` | A behavior that starts and stops the network and spawns a player entity for each client. |
| `ENetTransport` | Sends the data, over ENet (UDP). Has `Port` (default 7777) and `Max Connections` (default 32). Put it on the same entity as the `NetworkManager`. |
| `NetworkIdentity` | Marks an entity as networked and gives it a `netId`. Every networked entity needs one. |
| `NetworkTransform` | Keeps an entity's `Entity3D` position, rotation and scale in step across peers, with interpolation. |
| `NetworkBehavior` | Base class for your own networked behaviors. |
| `NetworkServer` / `NetworkClient` | Static APIs for the server and client sides. |

## Starting a session

Add an entity with an `ENetTransport` and a `NetworkManager` to your scene, in code or in Sunaba Studio, and set the manager's player prefab. Then:

```haxe
var manager = NetworkManager.singleton;
manager.startHost();      // server + local player
// or
manager.networkAddress = "192.168.1.20";
manager.startClient();    // join a server
// or
manager.startServer();    // dedicated server, no local player
manager.stop();
```

Subclass `NetworkManager` to react to `onServerConnect`, `onServerDisconnect`, `onClientConnect`, `onClientDisconnect`, `onServerError`, `onClientError` and so on, or override `createPlayer(connection)` to build player entities yourself.

## Spawning entities

Only the server creates networked entities. Each needs a `NetworkIdentity`, and should be in the scene first:

```haxe
var prefab = new Prefab();
prefab.load("app://Coin.vpfb");
var coin = prefab.instance();
scene.addEntity(coin);
NetworkServer.spawn(coin);          // now exists on every client
// later
NetworkServer.destroy(coin);        // removed everywhere
```

Pass a connection as the second argument of `spawn` to give that client ownership. Clients can only create a spawned prefab if its path is in the `NetworkManager`'s `spawnPrefabs` (or registered with `NetworkClient.registerPrefab`).

## Writing a NetworkBehavior

Extend `NetworkBehavior` and use annotations for what goes over the network:

```haxe
import sunaba.multiplayer.NetworkBehavior;

class PlayerController extends NetworkBehavior {
	// Set on the server, sent to every client when it changes.
	@:syncVar public var displayName: String;
	// The hook runs on clients when the value changes.
	@:syncVar(hook = onColorChanged) public var color: Int;

	function onColorChanged(old: Int, value: Int) {
		// update the material
	}

	public override function onUpdate(deltaTime: Float) {
		// Only the player that belongs to this client reads input.
		if (!isLocalPlayer) return;
		if (InputService.isKeyPressed(Key.c)) cmdNextColor();
	}

	// Called on the owning client, runs on the server.
	@:command
	public function cmdNextColor() {
		color = (color + 1) % 4;
	}

	// Called on the server, runs on every client.
	@:clientRpc
	public function rpcCollected(total: Int) {
		trace(displayName + " has " + total);
	}
}
```

| Annotation | Called on | Runs on |
|---|---|---|
| `@:syncVar` | Set on the server | Value copied to every client |
| `@:command` | The owning client | The server |
| `@:clientRpc` | The server | Every client the entity is spawned on |
| `@:targetRpc` | The server | One client: the first argument, a `NetworkConnection` |

Rules the compiler enforces:

- A `@:syncVar` needs an explicit type and cannot be static.
- Remote methods cannot return a value, and every argument needs an explicit type.
- Supported types: `Int`, `Float`, `Bool`, `String`, `haxe.io.Bytes`, `Vector2`, `Vector3`, `Quaternion`, `NetworkIdentity`, and abstracts over those.
- A `@:command` whose last argument is a `NetworkConnection` receives the sender there; the client doesn't pass it.

Options:

- `@:command(requiresAuthority = false)` lets any client call the command, not only the owner.
- `@:clientRpc(channel = Channel.unreliable)` sends without guaranteed delivery. Everything is reliable by default.

## Networked lifecycle

On top of the [normal lifecycle](../scripting/entities-and-behaviors.md#lifecycle), a `NetworkBehavior` gets:

| Callback | When |
|---|---|
| `onStartServer()` / `onStopServer()` | The entity is spawned / removed on the server. |
| `onStartClient()` / `onStopClient()` | The entity is spawned / removed on a client, including the host. |
| `onStartAuthority()` | This client was given ownership. |
| `onStartLocalPlayer()` | This entity is this client's player. |

And these properties: `isServer`, `isClient`, `isOwned`, `isLocalPlayer`, `netId`, `identity`.

For data the annotations can't express, override `onSerialize(writer, initialState)` and `onDeserialize(reader, initialState)`, and call `setDirty()` when it changes.

## NetworkTransform

| Property | Default behavior |
|---|---|
| `Client Authority` | If on, the owning client moves the entity and the server relays it. If off, only the server moves it. |
| `Send Interval` | Seconds between snapshots. |
| `Sync Position` / `Sync Rotation` / `Sync Scale` | Which parts of the transform to send. |
| `Interpolate` | Play snapshots back smoothly. If off, receivers jump to each one. |

Call `teleport(position)` from whoever has authority to move an entity at once, without it sliding there.
