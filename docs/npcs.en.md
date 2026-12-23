# NPCs

A human-shaped NPC plays a song.
It uses the vanilla mannequin entity, so no other plugin is needed.

| Item | Value |
|---|---|
| Permission | `piano.npc` (default OP) |
| Storage | `plugins/Piano/npcs/<name>.yml` |
| Name | Korean, letters, digits, underscore, 1–16 characters |

## Creating

```text
/piano npc create <name> [skin]
```

```text
/piano npc create pianist
```

- The NPC appears at your position facing your direction.
- If you look at a placed piano (within 6 blocks), it stands in front of that piano facing the keys.
- Without a skin, or with a skin of `-`, it has the default look.

From the console, give the position.

```text
/piano npc create <name> <skin|-> <world> <x> <y> <z> [direction]
```

The direction is a yaw value and defaults to 0.

| yaw | Direction |
|---|---|
| 0 | South |
| 90 | West |
| 180 | North |
| 270 | East |

## Skin forms

| Form | Value |
|---|---|
| Player name | Letters, digits, underscore, 1–16 characters |
| Skin file URL | `http://textures.minecraft.net/texture/...` |
| Texture value | base64 string |

Change the skin later in the NPC screen of `/piano admin` or in `skin` in the NPC file.

## Song, part, range

| Command | Description |
|---|---|
| `/piano npc song <name> <song>` | Song to play |
| `/piano npc part <name> all` | Every note (default) |
| `/piano npc part <name> acc` | Everything except the melody |
| `/piano npc part <name> melody` | Melody only |
| `/piano npc part <name> range <from> [to]` | One section of the song |

```text
/piano npc song pianist twinkle
/piano npc part pianist range 0:30 1:15
```

- Changing the song while playing restarts with the new song.
- The start and end are in seconds or minutes:seconds.
- The end must be after the start, and without an end the section runs to the end of the song.
- A section changed while playing applies from the next play.
- The part names can also be written as `전체`, `반주`, `메인`, `부분`.

The melody and accompaniment rule is in [Auto play and MIDI](auto-play.en.md).

## Play, stop, loop

| Command | Description |
|---|---|
| `/piano npc play <name...>` | Starts playing, several names start at the same moment |
| `/piano npc play all` | Starts every NPC together |
| `/piano npc stop <name...>` | Stops |
| `/piano npc stop all` | Stops every NPC |
| `/piano npc loop <name> [on\|off]` | Loop, toggles without a value |

- The NPC stops 2 seconds after the song ends, or plays again from the start with loop on.
- An NPC that was looping keeps playing after a server restart.

Example of two NPCs sharing the parts.

```text
/piano npc create left
/piano npc create right
/piano npc song left twinkle
/piano npc song right twinkle
/piano npc part left acc
/piano npc part right melody
/piano npc play left right
```

## Other commands

| Command | Description |
|---|---|
| `/piano npc range <name> <blocks>` | Hearing distance (1–256) |
| `/piano npc volume <name> <5-100>` | Volume (%) |
| `/piano npc instrument <name> <instrument>` | Instrument |
| `/piano npc effect <name> <effect>` | Chord effect |
| `/piano npc move <name>` | Moves it to your position |
| `/piano npc sit <name>` | Toggles sitting and standing |
| `/piano npc remove <name>` | Delete |
| `/piano npc list` | List |

- Outside a stage only players within `range` blocks hear it, and the sound gets quieter toward the edge.
- Inside a [stage](stages.en.md) the NPC is heard across the whole stage regardless of `range`.
- Inside a stage the stage's effect replaces the NPC's effect.
- Instrument and effect names are the same as in [Playing](playing.en.md).
- `move` while looking at a placed piano puts the NPC in front of that piano.

!!! note
    A piano cannot be opened by anyone else while a playing NPC is within 2.5 blocks of its centre.

## Options

These are keys of the NPC file `plugins/Piano/npcs/<name>.yml`, where values changed by commands and `/piano admin` are also saved.
Values edited in the file are read when the server starts and when `/piano reload` is run.

| Option | Values | Default | Description |
|---|---|---|---|
| `world` | World name | | World it stands in |
| `x`, `y`, `z` | Number | | Position |
| `yaw` | Number | | Facing direction |
| `skin` | Player name, skin URL, texture value | `''` | Empty gives the default look |
| `song` | Song name | `''` | Song to play |
| `part` | all, acc, melody, range | all | Part to play |
| `part-from` | Seconds | 0.0 | Start of the section when `part` is `range` |
| `part-to` | Seconds | 0.0 | End of the section, 0 plays to the end |
| `instrument` | Instrument name | `play.default-sound` | Instrument |
| `effect` | default, effect name | default | Chord effect, default follows `play.default-effect` |
| `range` | 1–256 | 32 | Hearing distance (blocks) |
| `volume` | 5–100 | 100 | Volume (%) |
| `loop` | true, false | false | Plays again from the start when the song ends |
| `sit` | true, false | false | Sitting pose |
| `playing` | true, false | | Playing state, true starts, false stops |
| `nametag` | true, false, default | true | Name tag above the head |
| `nametag-text` | Text up to 256 characters, default | `'{name}'` | Name tag text |
| `nametag-height` | −1–3, default | 0.3 | Height of the name tag above the head (blocks) |
| `now-playing` | true, false, default | true | Shows "♪ song title" under the name tag while playing |
| `scale` | 0.25–4, default | 1.0 | Body scale |
| `glow` | true, false, default | false | Glowing outline |
| `glow-color` | Colour name, default | white | Glow colour |
| `hand` | Item name, default | `''` | Item in hand, empty for none |

## Appearance options

The appearance options are `nametag` through `hand`.

- A value of `default` follows the key of the same name in `npc.defaults` in `config.yml`.
- The defaults in the table above are the initial values of `npc.defaults`.
- Appearance options have no command and are changed in the NPC file, in the NPC screen of `/piano admin`, or in `npc.defaults`.

| Item | Rule |
|---|---|
| `{name}` in `nametag-text` | Replaced by the NPC name |
| Colours in `nametag-text` | & codes such as `&a`, MiniMessage such as `<gold>` |
| Line break in `nametag-text` | `\n` |
| Song title of `now-playing` | Song name without the folder, `_` replaced by a space |
| `glow-color` examples | white, yellow, gold, red, light_purple, dark_purple, blue, aqua, green, dark_green, gray, black |
| `hand` example | `stick` |
| `npc.seat-offset` | Sitting height offset (−2–2, default 0.0) |

An example NPC file is in [npcs](config/npcs.en.md).
