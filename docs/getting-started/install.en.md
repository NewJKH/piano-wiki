# Installation

## Requirements

| Item | Value |
|---|---|
| Server | Paper 26.4.1 (verified on build 81) |
| Java | 25 |
| Client | Minecraft 26.4.1, no mod |
| Plugin dependencies | None (ItemsAdder is optional) |

## Plugin

1. Put `Piano-0.23.2.jar` in the server's `plugins` folder.
2. Start the server.

## Resource pack

`Piano-resourcepack-0.23.2.zip` holds the piano screen, the keys, the instrument sounds and the piano model.

Distribute it in one of three ways.

| Method | Description |
|---|---|
| Server resource pack | Set the zip as `resource-pack` in `server.properties` |
| ItemsAdder | The plugin exports the pack contents to the ItemsAdder folder |
| Manual | Put the zip in the client's `resourcepacks` folder and enable it in the options |

!!! warning
    Without the resource pack the keys are not visible.
    No sound plays either.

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
