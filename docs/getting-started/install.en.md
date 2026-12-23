# Installation

## Requirements

| Item | Value |
|---|---|
| Server | Paper 26.4.1 (verified on build 81) |
| Java | 25 |
| Client | Minecraft 26.4.1, no mod |
| Plugin dependencies | None (ItemsAdder is optional) |

## Plugin

1. Put `Piano-0.24.0.jar` in the server's `plugins` folder.
2. Start the server.

## Resource pack

`Piano-resourcepack-0.24.0.zip` holds the piano screen, the keys, the instrument sounds and the piano model.

The resource pack is inside the plugin jar, so the plugin delivers it to the players without a separate upload.

| Method | `resource-pack.mode` | Description |
|---|---|---|
| Sent by the plugin | `send` | The plugin sends it as an extra pack |
| ItemsAdder | `itemsadder` | The pack contents are exported to the ItemsAdder folder |
| Nexo | `nexo` | The pack is put into Nexo's `pack/external_packs` |
| Oraxen | `oraxen` | The pack contents are put into Oraxen's `pack/assets` |
| Off | `off` | Nothing is done |

The default `auto` merges into the pack of ItemsAdder, Nexo or Oraxen, in that order, when one is installed, and works as `send` when none is.

### Sent by the plugin

The plugin sends an extra pack of its own next to the server pack, so it also works when `server.properties` already has another resource pack.
A web server inside the plugin serves the pack file, so TCP port 8163 must be open in the firewall and the router.
If the port cannot be opened, upload the pack zip elsewhere and put its address in `resource-pack.url`.

| Key | Values | Default | Description |
|---|---|---|---|
| `resource-pack.host` | true, false | true | Serves the pack from the web server inside the plugin |
| `resource-pack.port` | port | 8163 | Port of the web server |
| `resource-pack.public-address` | auto, domain, IP | auto | Address the players download from, auto uses the address each player typed to join |
| `resource-pack.url` | address | '' | External pack address, the web server is not started when set |
| `resource-pack.url-sha1` | SHA-1 | '' | SHA-1 of the external pack file |
| `resource-pack.required` | true, false | false | Kicks players who decline the pack |

If the port is already in use, the console shows a warning and no pack is sent.
Sending an extra pack works on server 1.20.3 and newer.
When a player does not get the pack, the console shows the player's name and the status.

!!! warning
    Without the resource pack the keys are not visible and no sound plays.

!!! warning
    The pack cannot be used together with another resource pack that changes the anvil screen.

### ItemsAdder

If ItemsAdder is on the server, the plugin extracts the resource pack inside the jar to `plugins/ItemsAdder/contents/piano/resourcepack/assets/`.

| Item | Values | Default | Description |
|---|---|---|---|
| Export time | | | 5 seconds after server start, only when the plugin jar changed |
| `/piano iaexport` | | | Manual export (permission `piano.place`) |
| `resource-pack.itemsadder-export` | true, false | true | Automatic export |
| `resource-pack.itemsadder-auto-zip` | true, false | true | Runs ItemsAdder's `iazip` after the export |

If `itemsadder-auto-zip` is `false`, run `iazip` from the console.

### What the pack changes

| Item | Contents |
|---|---|
| Namespace | `piano` |
| Sounds | `piano:<instrument>.key.<midi>`, `piano:<instrument>.sus.<midi>` |
| Models | `piano:upright`, `piano:blank` |
| Fonts | `piano:hud`, `piano:gui` |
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

The song `twinkle` is added when the `songs` folder is first created.

## First start

1. Start the server.
2. Check that `plugins/Piano/config.yml` exists.
3. Join with a client that has the resource pack applied.
4. Set the keyboard to English input.
5. Type `/piano`.

Piano sound follows the "Jukebox/Note Blocks" volume slider.

The next page is [First piano](first-piano.en.md).
