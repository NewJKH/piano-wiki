# NPC files

The path is `plugins/Piano/npcs/<name>.yml`.
One file is one NPC, and the file name is the NPC name.
A name is 1 to 16 Korean or English letters, digits or underscores.
Changes made by command or on the `/piano admin` screen are saved to this file.

## Applying changes

The files are read when the server starts and when `/piano reload` is run.
Changes made by command or on the `/piano admin` screen apply at once.

| Situation | Result |
|---|---|
| File edited | Applied on the next `/piano reload` |
| New file | NPC created on the next `/piano reload` |
| File deleted | NPC removed on the next `/piano reload` |
| Bad value | That key keeps its old value, console warning |
| File is not readable as YAML | Previous settings kept |
| New file without the location keys | No NPC created, console warning |
| `song` is not in the song list | Console warning |

Console lines:

```text
NPC pianist: file changes applied.
NPC pianist: created from the file.
NPC pianist: the file was deleted, NPC removed.
NPC pianist: volume value 'x' does not fit, keeping '100'.
```

## Location

`world`, `x`, `y` and `z` are required when a new NPC is created from a file.

| Key | Values | Description |
|---|---|---|
| `world` | world name | World the NPC stands in |
| `x`, `y`, `z` | number | Place the NPC stands at |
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
| `playing` | true, false | false | Playing state. true starts, false stops |

Changing `song` stops the song that is playing, and with `playing` at `true` the new song starts.
When `part-to` is before `part-from` the NPC plays to the end of the song.
On server start only NPCs with both `loop` and `playing` at `true` continue playing.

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

`default` in an appearance key follows the value of the same name in `npc.defaults` of [config.yml](config-yml.en.md).
An applied change to `npc.defaults` also applies to every NPC that uses `default`.
The comments in the file show the current defaults.

| Key | Initial value in `npc.defaults` |
|---|---|
| `nametag` | true |
| `nametag-text` | '{name}' |
| `nametag-height` | 0.3 |
| `now-playing` | true |
| `scale` | 1.0 |
| `glow` | false |
| `glow-color` | white |
| `hand` | '' |

`default` in `effect` follows `play.default-effect`.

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

An `npcs.yml` from before 0.18.0 is moved to `npcs/<name>.yml` on the first start, and the original is kept as `npcs.yml.bak`.
Nothing is moved when the `npcs/` folder already exists.
