# NPC files

Each NPC is saved in one file, `plugins/Piano/npcs/<name>.yml`, and the file name is the NPC name. A name is 1–16 Korean characters, letters, digits or underscores. Values changed by commands or on the `/piano admin` screen are saved to this file as well.

## Applying changes

Edited, added and deleted files are applied with `/piano reload`: a new file becomes an NPC, and the NPC of a deleted file is removed. Invalid values are rolled back and logged to the console. A `song` that is not in the song list is also logged, and a file that fails YAML parsing keeps its previous settings.

## Location

`world`, `x`, `y` and `z` are required when an NPC is created from a file. Without them no NPC is created, and it is logged to the console.

| Key | Values | Description |
|---|---|---|
| `world` | world name | World of the NPC's own spot |
| `x`, `y`, `z` | number | The NPC's own spot |
| `yaw` | number | Direction it faces. 0 south, 90 west, 180 north, 270 east |

## Performance

| Key | Values | Default | Description |
|---|---|---|---|
| `skin` | player name, skin address, texture value | '' | Skin. Empty means the default look |
| `song` | song name | '' | Song to play. A song in a folder is `folder/song` |
| `part` | all, acc, melody, range | all | Part. All, accompaniment, melody, section |
| `part-from` | seconds | 0.0 | Start of the section when `part` is `range` |
| `part-to` | seconds | 0.0 | End of the section. 0 means to the end of the song |
| `instrument` | instrument name | `play.default-sound` | Instrument |
| `effect` | default, effect name | default | Chord effect. default uses `play.default-effect` |
| `range` | 1~256 | 32 | Distance the sound carries (blocks) |
| `volume` | 5~100 | 100 | Volume (%) |
| `loop` | true, false | false | Starts again when the song ends |
| `sit` | true, false | false | Seated pose |
| `piano-search-radius` | default, 1~64 | default | Radius in which a placed piano is looked for (blocks) |
| `piano` | 'world x y z' | '' | Piano to pin to. Empty takes the nearest free piano in the radius |
| `return-home` | default, true, false | default | Returns to its own spot when playing ends |
| `playing` | true, false | false | Playing state. true starts, false stops |

Changing `song` stops the song that is playing, and with `playing` at `true` the new song starts. When `part-to` is not after `part-from`, the NPC plays to the end of the song. After a server restart only NPCs with both `loop` and `playing` at `true` play again, from the start.

When `playing` becomes `true` the NPC walks to a piano, sits down and plays. With no free piano in the radius it does not play, and it is logged to the console. `piano` is the coordinates of a block the placed piano occupies, and it is saved when the NPC is pinned with `/piano npc piano <name>`.

## Appearance

| Key | Values | Default | Description |
|---|---|---|---|
| `nametag` | default, true, false | default | Name tag above the head |
| `nametag-text` | default, text up to 256 characters | default | Text of the name tag. `{name}` is the NPC name |
| `nametag-height` | default, -1~3 | default | Height of the name tag above the head (blocks) |
| `now-playing` | default, true, false | default | The "♪ song title" line under the name tag while playing |
| `scale` | default, 0.25~4 | default | Body size multiplier |
| `glow` | default, true, false | default | Glowing outline around the body |
| `glow-color` | default, colour name | default | Colour of the glow |
| `hand` | default, item name | default | Item in the hand. Empty means nothing |

## default

An appearance key at `default` uses the value of the same name in `npc.defaults` of [config.yml](config-yml.en.md), and a change to `npc.defaults` changes every NPC that uses `default`. `effect` at `default` uses `play.default-effect`, and `piano-search-radius` and `return-home` at `default` use `npc.piano-search-radius` (default 16) and `npc.return-home` (default false).

## Example

`plugins/Piano/npcs/pianist.yml`

```yaml
world: world
x: 110.5
y: 64.0
z: -8.4
yaw: 180.0

skin: ''
song: twinkle
part: all
part-from: 0.0
part-to: 0.0
instrument: grand
effect: default
range: 32
volume: 100
loop: false
sit: false

piano-search-radius: default
piano: ''
return-home: default

nametag: default
nametag-text: '&e{name}'
nametag-height: default
now-playing: default
scale: 1.2
glow: true
glow-color: gold
hand: default

playing: false
```

## Old file

An `npcs.yml` from before 0.18.0 is converted to `npcs/<name>.yml` on server start, and the original is kept as `npcs.yml.bak`. It is not converted when the `npcs/` folder already exists.
