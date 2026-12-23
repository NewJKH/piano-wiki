# config.yml

The path is `plugins/Piano/config.yml`.
Every key has a comment in the server language that describes it.

## Applying changes

Edit the file, then run `/piano reload` to apply it.
Changes made with commands or on the `/piano admin` settings screen apply at once and are saved to the same file.

| Situation | Result |
|---|---|
| Server start | File is read |
| File edited, then `/piano reload` | Applied |
| Change by command or on the `/piano admin` settings screen | Applied at once, saved to the same file |
| Bad value | That key keeps its old value, console warning |

The console warning for a bad value:

```text
config.yml: <key> value '…' is not valid, keeping '…'.
```

These values are bad values.

- Anything other than true/false in a true/false key
- A non-number in a number key
- A negative number in a number key (except `piano.model-yaw-offset`, `npc.seat-offset`, `npc.defaults.nametag-height`)
- An unknown instrument, effect, colour or item name
- Anything other than `everyone`, `op`, `none` in a `permissions` key

## Migration from the old format

A `config.yml` from before 0.19.0 has flat keys without sections.
The plugin moves these keys into sections once, on the first start, and keeps the original as `config.yml.bak`.
An existing `config.yml.bak` is not overwritten.
The old `server-name` key is removed.

| Old name | New name |
|---|---|
| `give-item-on-join` | `general.give-item-on-join` |
| `default-sound` | `play.default-sound` |
| `default-effect` | `play.default-effect` |
| `effect-size` | `effect.size` |
| `effect-amount` | `effect.amount` |
| `effect-low` | `effect.low` |
| `effect-mid` | `effect.mid` |
| `effect-high` | `effect.high` |
| `effect-low-max` | `effect.low-max` |
| `effect-high-min` | `effect.high-min` |
| `effect-notes` | `effect.notes` |
| `effect-window-ms` | `effect.window-ms` |
| `auto-volume-min` | `auto.volume-min` |
| `midi-max-kb` | `auto.midi-max-kb` |
| `midi-max-notes` | `auto.midi-max-notes` |
| `max-placed-pianos` | `piano.max-placed` |
| `piano-lock-idle-seconds` | `piano.lock-idle-seconds` |
| `model-yaw-offset` | `piano.model-yaw-offset` |
| `anvils` | `piano.anvils` |
| `stage-default-max-pianos` | `stage.default-max-pianos` |
| `stage-max-bars` | `stage.max-bars` |
| `stage-max-ambient` | `stage.max-ambient` |
| `npc-seat-offset` | `npc.seat-offset` |
| `itemsadder-export` | `resource-pack.itemsadder-export` |
| `itemsadder-auto-zip` | `resource-pack.itemsadder-auto-zip` |
| `smp-link` | `smp.link` |
| `server-id` | `smp.server-id` |

## general

| Key | Values | Default | Description |
|---|---|---|---|
| `general.give-item-on-join` | true, false | true | Gives the piano item on join |
| `general.language` | auto, ko_kr, en_us, ja_jp, zh_cn | auto | Language of the texts. auto uses each player's client language |

The language rules are in [Language files](lang.en.md).

## play

| Key | Values | Default | Description |
|---|---|---|---|
| `play.default-sound` | grand, classic, felt, electric, harp, guitar, xylophone, musicbox, handpan, vibraphone, marimba, kalimba, pad | grand | Instrument for players who have never chosen one |
| `play.default-effect` | none, range, random, cherry, note, sparkle, snow, heart, firefly | range | Effect for players who have never chosen one. range means by pitch range |

## effect

The effect for chords played outside a stage.

| Key | Values | Default | Description |
|---|---|---|---|
| `effect.notes` | 1~10 | 3 | Number of notes needed for the effect |
| `effect.window-ms` | 20~2000 | 200 | Time window for those notes (ms) |
| `effect.size` | 1~64 | 10.0 | Side length of the box the effect spreads over (blocks) |
| `effect.amount` | 0~300 | 40 | Particles in one effect |
| `effect.low` | effect name | firefly | Effect of low chords with range |
| `effect.mid` | effect name | cherry | Effect of middle chords with range |
| `effect.high` | effect name | sparkle | Effect of high chords with range |
| `effect.low-max` | 0~127 | 51 (D#3) | A chord is low when its average MIDI number is at or below this |
| `effect.high-min` | 0~127 | 76 (E5) | A chord is high when its average MIDI number is at or above this |

With `random` in `effect.low`, `effect.mid` or `effect.high`, that range gets a random effect for each chord.

## auto

| Key | Values | Default | Description |
|---|---|---|---|
| `auto.volume-min` | 0~1 | 0.12 | Volume of the softest note in auto play |
| `auto.midi-max-kb` | KB | 2048 | Larger MIDI files are not converted |
| `auto.midi-max-notes` | note count | 30000 | Songs with more notes are not added |

## piano

| Key | Values | Default | Description |
|---|---|---|---|
| `piano.max-placed` | 0 or more | 0 | Limit of placed pianos on the whole server. 0 means no limit |
| `piano.lock-idle-seconds` | seconds | 180 | Time without a key press after which a standing piano is freed. 0 means off |
| `piano.model-yaw-offset` | 0, 90, 180, 270 | 0 | Direction correction of placed piano models. Use 180 if they face the wrong way |
| `piano.sit` | true, false | true | Right-clicking a placed piano seats the player at the keys |
| `piano.camera` | orbit, fixed, off | orbit | The view while playing a placed piano. orbit circles it, fixed stays in one spot, off keeps the player's own view |
| `piano.camera-radius` | blocks | 7.0 | Distance of the view from the piano. Shorter when blocks are in the way |
| `piano.camera-height` | blocks | 3.5 | Height of the view above the floor of the piano |
| `piano.camera-seconds` | seconds | 20 | Time for one turn around the piano |
| `piano.anvils` | list | [] | Locations of anvils marked as pianos. Managed with `/piano set`, `/piano unset` |

## stage

| Key | Values | Default | Description |
|---|---|---|---|
| `stage.default-max-pianos` | 0 or more | 0 | Piano limit of one stage when its `max-pianos` is `default`. 0 means no limit |
| `stage.max-bars` | 10~1000 | 150 | Upper limit of light bars in the air at once on one stage |
| `stage.max-ambient` | 100~5000 | 1200 | Upper limit of sparkles one stage makes per second |

The options of each stage are in [Stage files](stages.en.md).

## npc

| Key | Values | Default | Description |
|---|---|---|---|
| `npc.seat-offset` | -2~2 | 0.0 | Height correction of a seated NPC (blocks) |
| `npc.defaults.nametag` | true, false | true | Name tag above the head |
| `npc.defaults.nametag-text` | text | '{name}' | Text of the name tag. `{name}` is the NPC name |
| `npc.defaults.nametag-height` | -1~3 | 0.3 | Height of the name tag above the head (blocks) |
| `npc.defaults.now-playing` | true, false | true | The "♪ song title" line under the name tag while playing |
| `npc.defaults.scale` | 0.25~4 | 1.0 | Body size multiplier |
| `npc.defaults.glow` | true, false | false | Glowing outline around the body |
| `npc.defaults.glow-color` | white, yellow, gold, red, light_purple, dark_purple, blue, aqua, green, dark_green, gray, black and others | white | Colour of the glow |
| `npc.defaults.hand` | item name | '' | Item in the hand. Example: `stick`. Empty means nothing |

`npc.defaults` holds the appearance defaults of every NPC, and a key of the same name in an NPC file follows this value when it is `default`.
Colour `nametag-text` with & codes such as `&a` or MiniMessage such as `<gold>`, and split lines with `\n`.
The keys of each NPC are in [NPC files](npcs.en.md).

## resource-pack

| Key | Values | Default | Description |
|---|---|---|---|
| `resource-pack.mode` | auto, send, itemsadder, nexo, oraxen, off | auto | How the resource pack reaches the players |
| `resource-pack.host` | true, false | true | With `send`, serves the pack from the web server inside the plugin |
| `resource-pack.port` | port | 8163 | Port of the pack web server |
| `resource-pack.public-address` | auto, domain, IP | auto | Address the players download the pack from |
| `resource-pack.url` | address | '' | External pack address, the web server is not started when set |
| `resource-pack.url-sha1` | SHA-1 | '' | SHA-1 of the external pack file |
| `resource-pack.required` | true, false | false | Kicks players who decline the pack |
| `resource-pack.itemsadder-export` | true, false | true | Exports the resource pack contents to the ItemsAdder folder when ItemsAdder is installed |
| `resource-pack.itemsadder-auto-zip` | true, false | true | Runs ItemsAdder's `/iazip` after the export |

## permissions

Sets who gets each permission by default.

| Value | Who |
|---|---|
| `everyone` | Every player |
| `op` | OPs |
| `none` | Players given the permission by a permission plugin |

| Key | Default | Permission | Description |
|---|---|---|---|
| `permissions.use` | everyone | `piano.use` | Open and play the piano |
| `permissions.sound` | everyone | `piano.sound` | Change the instrument |
| `permissions.effect` | everyone | `piano.effect` | Change the effect |
| `permissions.sustain` | everyone | `piano.sustain` | Switch sustain |
| `permissions.auto` | everyone | `piano.auto` | Auto play |
| `permissions.item` | everyone | `piano.item` | Get the piano item |
| `permissions.place` | op | `piano.place` | Place and take back pianos |
| `permissions.anvil` | op | `piano.anvil` | Mark or unmark an anvil as a piano |
| `permissions.npc` | op | `piano.npc` | Manage NPCs |
| `permissions.stage` | op | `piano.stage` | Manage stages |
| `permissions.reload` | op | `piano.reload` | Read the settings again |
| `permissions.others` | op | `piano.others` | Use commands on another player |
| `permissions.admin` | op | `piano.admin` | Admin screen and update notices |
| `permissions.bypass` | none | `piano.bypass` | Open a piano someone else is playing |

An applied change takes effect at once for players who are online.
A permission plugin takes precedence over these defaults.
The detailed rules are in [Permissions](../permissions.en.md).

## update

| Key | Values | Default | Description |
|---|---|---|---|
| `update.check` | true, false | true | Checks for a new version every 6 hours. No server information is sent |
| `update.notify-ops` | true, false | true | Tells OPs and players with `piano.admin` about a new version when they join |

The behaviour is in [Updates](../updates.en.md).

## smp

| Key | Values | Default | Description |
|---|---|---|---|
| `smp.link` | true, false | true | Turns the Star Music Player link on or off |
| `smp.join-notice` | everyone, op, off | everyone | Who gets the Discord notice in chat on join. op means OPs and players with `piano.admin` |
| `smp.server-id` | generated | | Identifier made automatically. Do not change it |

A player who joins gets the Star Music Player Discord notice once in chat, and only that player sees it.
To turn the notice off, set `smp.join-notice` to `off` and run `/piano reload`.
To show it only to OPs and players with `piano.admin`, set it to `op`.

Over 400 music MIDI files are available from the Star Music Player Discord (<https://discord.gg/zmVwZ4tj48>).

## Full structure

```yaml
general:
  give-item-on-join: true
  language: auto
play:
  default-sound: grand
  default-effect: range
effect:
  notes: 3
  window-ms: 200
  size: 10.0
  amount: 40
  low: firefly
  mid: cherry
  high: sparkle
  low-max: 51
  high-min: 76
auto:
  volume-min: 0.12
  midi-max-kb: 2048
  midi-max-notes: 30000
piano:
  max-placed: 0
  lock-idle-seconds: 180
  model-yaw-offset: 0
  sit: true
  camera: orbit
  camera-radius: 7.0
  camera-height: 3.5
  camera-seconds: 20
  anvils: []
stage:
  default-max-pianos: 0
  max-bars: 150
  max-ambient: 1200
npc:
  seat-offset: 0.0
  defaults:
    nametag: true
    nametag-text: '{name}'
    nametag-height: 0.3
    now-playing: true
    scale: 1.0
    glow: false
    glow-color: white
    hand: ''
resource-pack:
  mode: auto
  host: true
  port: 8163
  public-address: auto
  url: ''
  url-sha1: ''
  required: false
  itemsadder-export: true
  itemsadder-auto-zip: true
permissions:
  use: everyone
  sound: everyone
  effect: everyone
  sustain: everyone
  auto: everyone
  item: everyone
  place: op
  anvil: op
  npc: op
  stage: op
  reload: op
  others: op
  admin: op
  bypass: none
update:
  check: true
  notify-ops: true
smp:
  link: true
  join-notice: everyone
```
