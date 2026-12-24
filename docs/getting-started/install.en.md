# Installation

## Requirements

| Item | Value |
|---|---|
| Server | Paper 1.21.4 to 26.4.1 |
| Java | 21 or later |
| Client | Same version as the server, no mod |
| Plugin dependencies | None (ItemsAdder and PacketEvents are optional) |
| PacketEvents | When installed, stage bars are sent as packets only. Paper 26.4.1 needs 2.15.2 or later (a development build for now). With a version that does not fit, the plugin works as without it |

## Supported versions

The jar and the resource pack zip are the same files on every version.

| Server | Status | Difference |
|---|---|---|
| Paper 26.4.1 | Verified in game | None |
| Paper 26.1.2, 1.21.10, 1.21.11 | Server start and commands verified | None |
| Paper 1.21.5, 1.21.8 | Server start and commands verified | NPCs and the pianist's body copy are armour stands wearing the skin as a head |
| Paper 1.21.4 | Server start and commands verified | As above, and the `firefly` effect uses the glow particle |

The client screen and sound on versions other than 26.4.1 are not verified.

## Plugin

1. Put `Piano-0.27.4.jar` in the server's `plugins` folder.
2. Start the server.

## Resource pack

The piano screen, the keys, the instrument sounds and the piano model are in the resource pack `Piano-resourcepack-0.27.4.zip`. The pack is also inside the plugin jar, and the plugin sends it to the players.

`resource-pack.mode` sets how the pack is delivered. The default `auto` checks for ItemsAdder, Nexo and Oraxen in that order and merges into the pack of the installed one, and works as `send` when none is installed.

| Method | `resource-pack.mode` | Description |
|---|---|---|
| Sent by the plugin | `send` | The plugin sends it directly as an extra pack |
| ItemsAdder | `itemsadder` | The pack contents are exported to the ItemsAdder folder |
| Nexo | `nexo` | The pack is put into Nexo's `pack/external_packs` |
| Oraxen | `oraxen` | The pack contents are put into Oraxen's `pack/assets` |
| Off | `off` | Nothing is done |

### Sent by the plugin

A web server inside the plugin serves the pack file, and TCP port 8163 must be open in the firewall and the router. If the port cannot be opened, the pack zip is uploaded elsewhere and its address goes in `resource-pack.url`. The pack is sent as an extra pack separate from the server pack and applies together with the resource pack of `server.properties`.

| Key | Values | Default | Description |
|---|---|---|---|
| `resource-pack.host` | true, false | true | Serves the pack from the web server inside the plugin |
| `resource-pack.port` | port | 8163 | Port of the web server |
| `resource-pack.public-address` | auto, domain, IP | auto | Address the players download from, auto uses the address each player typed to join |
| `resource-pack.url` | address | '' | External pack address, the web server is not started when set |
| `resource-pack.url-sha1` | SHA-1 | '' | SHA-1 of the external pack file |
| `resource-pack.required` | true, false | false | Kicks players who decline the pack |

If the port is already in use, no pack is sent and it is logged to the console. When a player does not get the pack, the player's name and the status are logged to the console. Sending an extra pack works on server 1.20.3 and newer.

!!! warning
    Without the resource pack the keys are not visible and no sound plays.

!!! warning
    The pack cannot be used together with another resource pack that changes the anvil screen.

### ItemsAdder

If ItemsAdder is on the server, the resource pack inside the jar is exported to `plugins/ItemsAdder/contents/piano/resourcepack/assets/`. The export runs 5 seconds after server start, only when the plugin jar has changed, and `/piano iaexport` (permission `piano.place`) exports again.

| Key | Values | Default | Description |
|---|---|---|---|
| `resource-pack.itemsadder-export` | true, false | true | Automatic export |
| `resource-pack.itemsadder-auto-zip` | true, false | true | Runs ItemsAdder's `iazip` after the export |

With `itemsadder-auto-zip` at `false`, `iazip` is run from the console by hand.

### What the pack changes

These are the items the resource pack adds or overwrites.

| Item | Contents |
|---|---|
| Namespace | `piano` |
| Sounds | `piano:<instrument>.key.<midi>`, `piano:<instrument>.sus.<midi>` |
| Models | `piano:upright`, `piano:blank` |
| Fonts | `piano:hud`, `piano:gui`, `piano:info` |
| Vanilla files | Anvil screen textures, `container.repair` in `minecraft/lang/*.json`, 3 characters in `minecraft/font/default.json` |

## Created files

| Path | Contents |
|---|---|
| `plugins/Piano/config.yml` | All settings |
| `plugins/Piano/lang/<code>.yml` | Language files |
| `plugins/Piano/songs/` | Songs for auto play (MIDI) |
| `plugins/Piano/cache/` | Converted MIDI data |
| `plugins/Piano/pianos.yml` | Positions of placed pianos |
| `plugins/Piano/stages/<name>.yml` | One file per stage |
| `plugins/Piano/npcs/<name>.yml` | One file per NPC |

## First start

1. Start the server. `plugins/Piano/config.yml` is created.
2. Join with a client that has the resource pack applied.
3. Set the keyboard to English input.
4. Type `/piano`.

Piano sound follows the "Jukebox/Note Blocks" volume slider. Placing a piano and taking it back is in [First piano](first-piano.en.md).
