# Minigames

A **minigame** is a multiplayer game played in rounds by the players of one room. One player hosts the room, the others join it with its code, everyone waits in a lobby, and the host starts rounds. Sunaba provides the room, the lobby, the ready checks, the scores and the results screen; you write the round.

To make one, start from the **Minigame - Haxe** template, or set `"type": "minigame"` in the [project file](../getting-started/project-file.md) and make `Main` extend `sunaba.Minigame`.

```haxe
import sunaba.Minigame;

class Main extends Minigame {
	public static function main() {
		new Main();
	}

	override function onSetup() {
		minPlayers = 2;
		playerPrefab = "app://Player.vpfb";
	}

	override function onRoundStart() {
		loadScene("app://Level.vscn");
	}

	override function onServerRoundStart() {
		// Host only: spawn the round's entities.
	}
}
```

`Minigame` extends `SimpleApp`, so `loadScene` is available. Inside a round, use [`sunaba.multiplayer`](networking.md) as usual: `NetworkBehavior`, `@:syncVar`, `@:command`, `NetworkServer.spawn`.

## Options

Set these in `onSetup()`. It runs before the room exists.

| Option | Default | Description |
|---|---|---|
| `gameName` | the project's `name` | Shown in the lobby, and used to tell this minigame's rooms from other games'. |
| `minPlayers` | 2 | Players needed before a round can start. |
| `maxPlayers` | 8 | Room size. |
| `requireReady` | true | Every player other than the host must be ready before a round can start. |
| `resetScoresEachRound` | true | Start every round from zero. |
| `endless` | false | No lobby and no end; see [Endless minigames](#endless-minigames). |
| `useLobbyUi` | true | Show the built-in lobby and results screens. Turn it off to draw your own from `phase` and `players`. |
| `playerPrefab` | none | Each player gets an instance of this prefab for the length of a round. |
| `spawnPrefabs` | `[]` | Other prefabs the host may spawn with `NetworkServer.spawn`. |

## Callbacks

Unless marked *host only*, these run the same way on every player's machine: the room state is kept on the host and copied to everyone.

| Callback | When |
|---|---|
| `onSetup()` | Set options. Runs before the room exists. |
| `onStart()` | The minigame is ready. Nobody is in a room yet. |
| `onRoomJoined()` | This player hosted or joined a room. |
| `onRoomLeft(reason)` | This player left the room, was disconnected, or failed to get in. |
| `onPlayerJoined(player)` / `onPlayerLeft(player)` | Someone else joined or left. |
| `onRoomChanged()` | Anything in the room changed: players, ready states, scores or the phase. |
| `onRoundStart()` | A round started, before its entities are spawned. A player who joins mid-round gets this too. |
| `onRoundUpdate(deltaTime)` | Every frame during a round. |
| `onRoundEnd()` | A round ended. Scores in `players` are final. |
| `onReturnToLobby()` | The host went from the results back to the lobby. |
| `onServerRoundStart()` | *Host only.* Every player's entity exists. Spawn the round's entities here. |
| `onServerRoundEnd()` | *Host only.* The round is ending. Player entities are destroyed right after this. |
| `createPlayerEntity(player, connection)` | *Host only.* Makes a player's entity. Instances `playerPrefab` by default; override to set it up first, or return `null` for no player entities. |

## Room state

| Member | Description |
|---|---|
| `Minigame.current` | The running minigame. |
| `phase` | `offline`, `connecting`, `lobby`, `playing` or `results`. |
| `players` | `MinigamePlayer`s: `peerId`, `name`, `ready`, `score`, `inRound`, `isLocal`, `isHost`. |
| `localPlayer` | This machine's player. |
| `isHost`, `inRoom` | Where this player stands. |
| `round`, `roomName`, `roomCode` | The current room. |
| `networkScene` | The scene networked entities live in. It stays loaded when `loadScene` swaps the level. |

## Rooms, rounds and scores

| Method | Description |
|---|---|
| `hostRoom(?name)` | Open a room and become its host. |
| `joinRoom(code)` | Join a room by its code. |
| `findRooms(callback)` | List this minigame's open rooms. |
| `leaveRoom()` | Leave. If the host leaves, the room closes for everyone. |
| `setReady(ready)` | Mark this player ready or not. |
| `canStartRound()` | Whether the host could start a round now. |
| `startRound()` / `endRound()` / `returnToLobby()` | *Host only.* Move between phases. |
| `addScore(peerId, points = 1)` / `setScore(peerId, score)` | *Host only.* Change a player's score. |
| `getPlayer(peerId)` | A player by peer id (`NetworkConnection.peerId`, or the `ownerId` of an entity they own). |
| `getRanking()` | Players by score, highest first. Ties keep join order. |

With the built-in lobby UI you rarely call the room methods yourself.

## Online and local play

When the player is logged in to Sunaba, a room runs over WebRTC through a Sunaba lobby and works across the internet; its code is six characters. When playing offline it runs over ENet on the local network, and the room code is the host's address (`127.0.0.1` on the same machine). `findRooms` only lists rooms hosted by logged-in players. Override `createTransport(room)` to choose differently.

## Endless minigames

For a game with no rounds, where players come and go, set `endless = true` in `onSetup`. The round starts when the room opens, and everyone who joins drops straight into it with their own player entity. `minPlayers` and `requireReady` are ignored, and `onServerRoundStart` runs once. The host can still call `endRound()` to show results and `startRound()` to go again.

## Example

`demo/tests/test35` in the libsunaba repository is a complete minigame: players move around an arena and collect coins, and whoever has the most after 60 seconds wins. Its `Coin` behavior shows scoring from the server:

```haxe
var minigame = Minigame.current;
minigame.addScore(connection.peerId);
```
