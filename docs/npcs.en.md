# NPCs

A human-shaped NPC plays a song. It uses the vanilla mannequin entity, and no other plugin is needed. Creating and editing NPCs requires `piano.npc` (default OP). An NPC name is 1–16 Korean characters, letters, digits or underscores, and each NPC is saved in one file, `plugins/Piano/npcs/<name>.yml`.

An NPC takes no damage, knockback, fire or leash. With `npc.invulnerable` set to `false` in `config.yml` it does.

## Creating

```text
/piano npc create <name> [skin]
```

```text
/piano npc create pianist
```

The NPC is created at your position facing your direction. When you look at a placed piano (within 6 blocks), it stands in front of that piano facing the keys. Without a skin, or with `-`, it has the default look.

```text
/piano npc create <name> <skin|-> <world> <x> <y> <z> [direction]
```

From the console, the world and coordinates are given as well. The direction is a yaw value: 0 is south, 90 west, 180 north, 270 east, and it defaults to 0.

## Skin forms

The skin is one of: a player name (1–16 letters, digits or underscores), a skin file URL of the form `http://textures.minecraft.net/texture/...`, or a texture value (base64 string). After creation the skin is changed in the NPC screen of `/piano admin` or in `skin` in the NPC file.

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

The start and end of a section are in seconds or minutes:seconds, the end must be after the start, and without an end the section runs to the end of the song. A song changed while playing restarts at once with the new song, and a section changed while playing applies from the next play. The part names can also be written as `전체`, `반주`, `메인`, `부분`. The melody and accompaniment rule is in [Auto play and MIDI](auto-play.en.md).

## Play, stop, loop

| Command | Description |
|---|---|
| `/piano npc play <name...>` | Walks to a piano and starts playing, several names start at the same moment |
| `/piano npc play all` | Starts every NPC together |
| `/piano npc stop <name...>` | Stops |
| `/piano npc stop all` | Stops every NPC |
| `/piano npc loop <name> [on\|off]` | Loop, toggles without a value |

The NPC stops 2 seconds after the song ends, or plays again from the start with loop on. An NPC that was playing with loop on plays again from the beginning after a server restart.

Two NPCs that share the accompaniment and melody of one song and start at the same moment. Two free pianos must be within the search radius.

```text
/piano npc create left
/piano npc create right
/piano npc song left twinkle
/piano npc song right twinkle
/piano npc part left acc
/piano npc part right melody
/piano npc play left right
```

## Piano

An NPC plays only at a placed piano, and on play it takes the nearest free piano within its search radius. It walks to the seat in front of the keys, sits down, and then the song starts. Several NPCs started by one command start together once the last one is seated. Sound, effects and stage visuals come from that piano.

With no piano in reach the NPC does not play and the command replies "no piano nearby". A piano in use by a player or another NPC is refused with the occupant's name. A player who right-clicks a piano held by an NPC sees "… is playing" and the screen does not open.

On stop the NPC releases the piano and stays seated there, or walks back to its own spot when `return-home` is `true`. Playing stops when the held piano is removed.

| Command | Description |
|---|---|
| `/piano npc radius <name> <blocks\|default>` | Piano search radius (1–64), default follows `npc.piano-search-radius` (default 16) |
| `/piano npc piano <name>` | Pins the NPC to the placed piano you look at (within 6 blocks) |
| `/piano npc piano <name> clear` | Removes the pin |
| `/piano npc home <name> [on\|off\|default]` | Return to its own spot after playing, toggles without a value, default follows `npc.return-home` (default false) |

A pinned NPC uses only that piano regardless of the search radius, and does not play when that piano is gone or in another world.

## Other commands

| Command | Description |
|---|---|
| `/piano npc range <name> <blocks>` | Hearing distance (1–256) |
| `/piano npc volume <name> <5-100>` | Volume (%) |
| `/piano npc instrument <name> <instrument>` | Instrument |
| `/piano npc effect <name> <effect>` | Chord effect |
| `/piano npc move <name>` | Changes its own spot to your position |
| `/piano npc sit <name>` | Toggles sitting and standing |
| `/piano npc remove <name>` | Delete |
| `/piano npc list` | List |

Outside a stage the NPC is heard only within `range` blocks, and the sound gets quieter toward the edge. Inside a [stage](stages.en.md) it is heard across the whole stage regardless of `range`, and the stage's effect replaces the NPC's effect. Instrument and effect names are the same as in [Playing](playing.en.md). `move` while looking at a placed piano puts the NPC in front of that piano.

## Options

These are the keys of the NPC file `plugins/Piano/npcs/<name>.yml`. Values changed by commands and `/piano admin` are saved to this file. A file edited by hand is applied with `/piano reload`.

| Option | Values | Default | Description |
|---|---|---|---|
| `world` | World name | | World of its own spot |
| `x`, `y`, `z` | Number | | Its own spot |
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
| `piano-search-radius` | 1–64, default | default | Piano search radius (blocks), default follows `npc.piano-search-radius` |
| `piano` | `'world x y z'` | `''` | Piano to pin to, empty takes the nearest free piano |
| `return-home` | true, false, default | default | Return to its own spot after playing, default follows `npc.return-home` |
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

The appearance options are `nametag` through `hand`. A value of `default` follows the key of the same name in `npc.defaults` in `config.yml`. They have no command and are changed in the NPC file, in the NPC screen of `/piano admin`, or in `npc.defaults`.

In `nametag-text`, `{name}` is replaced by the NPC name, colours are & codes such as `&a` or MiniMessage such as `<gold>`, and `\n` breaks the line. The song title of `now-playing` is the song name without the folder, with `_` replaced by a space.

`glow-color` takes a colour name such as white, yellow, gold, red, light_purple, dark_purple, blue, aqua, green, dark_green, gray or black, and `hand` takes an item name such as `stick`. `npc.seat-offset` in `config.yml` (−2–2, default 0.0) adjusts the height of a sitting NPC.

An example NPC file is in [npcs](config/npcs.en.md).
