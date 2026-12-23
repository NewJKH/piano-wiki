# Admin screen

Open it with `/piano admin`, in game only.
It needs the permission `piano.admin`.
Changes on the screen apply at once and are saved to the same files as commands.
Button names on this page are the `en_us` texts.

## Click rules

| Kind of entry | Left click | Right click | Shift+click |
|---|---|---|---|
| A choice | Next value | Previous value | |
| A number | Up | Down | 5 times as much |
| An on/off entry | Toggle | Toggle | |

Exceptions are in the table of each screen.
Hovering over a button shows its description, the allowed values and the current value.
A value does not leave its allowed range.
The arrow "Back" returns to the previous screen.

## Chat prompts

Some buttons take a value from chat and the screen closes for the input.
What you type is not posted to chat.
Type `cancel` or `취소` to stop.

| Input | Button |
|---|---|
| Stage name | "New stage" on the stage list |
| NPC name | "New NPC" on the NPC list |
| Section range | Shift+click on "Part" on the NPC screen |
| Skin | "Skin" on the NPC screen |
| Name tag text | "Name tag text" on the NPC screen |

## First screen

The screen is named "Piano admin".

| Button | Action |
|---|---|
| Stages | Opens the stage list. Shows the number of stages |
| NPCs | Opens the NPC list. Shows the number of NPCs |
| Songs | Opens the song list. Shows the number of songs |
| Settings | Opens the `config.yml` settings screen |
| Close | Closes the screen |

## Stages

| Button | Action |
|---|---|
| A stage | Shows the area, the chord effect and the number of pianos. Click to open the stage screen. At most 45 shown |
| New stage | Type a name in chat. Gives the stage area wand |
| Back | First screen |

## Stage area wand

Given by "New stage" and "Set the area again".

| Control | Action |
|---|---|
| Left click a block | Marks the first corner |
| Right click a block | Marks the second corner |

With both corners marked, the stage is created or its area is changed, the wand disappears and the screen of that stage opens.
If the corners differ in height by less than 4 blocks, 8 blocks are added upward.
Corners in different worlds have to be marked again.
Blocks do not break while you hold the wand.
Without a free inventory slot you do not get the wand.

## Stage screen

Meanings and allowed values are in [Stage files](config/stages.en.md).

| Button | Option | Action |
|---|---|---|
| Light bars | `bars` | Left next, right previous |
| Bar colour mode | `color` | Left next, right previous |
| Single colour | `single` | Left next dye colour, right previous dye colour |
| Bar height | `height` | Left +1, right -1, Shift ±5 |
| Bar speed | `speed` | Left +1, right -1, Shift ±5 |
| Keyboard width | `width` | Left +1, right -1, Shift ±5 |
| Bar view distance | `range` | Left +8, right -8, Shift ±40 |
| Chord note count | `chord-notes` | Left +1, right -1, Shift ±5 |
| Chord time window | `chord-ms` | Left +50, right -50, Shift ±250 |
| Chord effect | `chord-effect` | Left next, right previous |
| Chord chime | `chord-sound` | Left next, right previous |
| Chord effect strength | `intensity` | Left +1, right -1 |
| Reacts to | `who` | Left next, right previous |
| Ambient sparkles | `ambient` | Left next, right previous |
| Sparkle amount | `ambient-density` | Left +1, right -1 |
| Sparkle style | `ambient-style` | Left next, right previous |
| Piano limit | `max-pianos` | Left +1, right -1, Shift ±5. Going below 0 gives default |

| Button | Action |
|---|---|
| Stage info | Shows the world, the area, the number of pianos and the file path. No click action |
| Set the area again | Gives the wand. Marking two corners changes the area and resets the light bar position |
| Move the bars to me | Moves the light bar position above your head. Low notes are on the left of where you look |
| Place the bars automatically | Resets the position to above a piano in the stage. Without a piano, the middle of the floor |
| Preview | Closes the screen and shows a scale and the chord effect once. Same as `/piano stage test`. Visible only from inside the stage |
| Delete | Opens the confirm screen. "Delete" removes the stage and its file. "Cancel" returns to the stage screen |
| Back | Stage list |

!!! warning
    A deletion cannot be undone.

## NPCs

| Button | Action |
|---|---|
| An NPC | Shows the song, part, instrument and location. "(playing)" follows the name while it plays. Click to open the NPC screen. At most 45 shown |
| Play all | Starts every NPC that has a song, at the same moment |
| New NPC | Type a name in chat. Created where you stand. In front of the placed piano you look at, if any. Opens the NPC screen |
| Stop all | Stops every NPC |
| Back | First screen |

## NPC screen

Meanings and allowed values are in [NPC files](config/npcs.en.md).

| Button | Option | Action |
|---|---|---|
| Song | `song` | Opens the song chooser. Click a song to set it |
| Part | `part` | Left next, right previous (all, accompaniment, melody). Shift+click takes a section range from chat |
| Instrument | `instrument` | Left next, right previous |
| Effect | `effect` | Left next, right previous. Includes default |
| Sound range | `range` | Left +8, right -8 (1~256) |
| Volume | `volume` | Left +10, right -10 (5~100) |
| Loop | `loop` | Toggle |
| Sit | `sit` | Toggle |
| Skin | `skin` | Type a player name, a skin address or a texture value in chat. `-` is the default look |
| Name tag | `nametag` | Left next, right previous (default, true, false) |
| Name tag text | `nametag-text` | Type in chat. `-` is default |
| Name tag height | `nametag-height` | Left +0.1, right -0.1. Shift+click is default |
| Now playing line | `now-playing` | Left next, right previous (default, true, false) |
| Size | `scale` | Left +0.1, right -0.1. Shift+click is default |
| Glow | `glow` | Left next, right previous (default, true, false) |
| Glow colour | `glow-color` | Left next colour, right previous colour. Includes default |
| Item in hand | `hand` | Left click is the item in your hand. Right click is an empty hand. Shift+click is default |

The format of a section range is `start end`, with values in seconds or min:sec such as `0:30 1:15`.
Without the end the section runs to the end of the song.
"(follows default)" comes after an appearance value that is `default`.

| Button | Action |
|---|---|
| Move here | Moves the NPC to where you stand. In front of the placed piano you look at, if any |
| Play / Stop | Starts or stops playing. Does not start without a song |
| Delete | Opens the confirm screen. "Delete" removes the NPC and its file |
| File | Shows the file path. No click action |
| Back | NPC list |

## Songs

| Button | Action |
|---|---|
| A song | Shows the number of notes. Click for a test play to yourself. Same as `/piano auto <song>` |
| Previous page / Next page | 45 songs per page |
| Stop test play | Stops the test play |
| Back | First screen |

Without songs a "No songs" notice is shown.
Opened from "Song" on the NPC screen, the same list opens as "Choose a song".
There a click on a song sets it as the song of that NPC and "Back" is the NPC screen.

## Settings

This screen changes the keys of `config.yml` and saves each change to `config.yml` at once.
The meanings are in [config.yml](config/config-yml.en.md).
For numbers, left click goes up, right click goes down, Shift is 5 times as much.
The range in brackets is what the screen allows.

| Button | Key | Action |
|---|---|---|
| Piano item on join | `general.give-item-on-join` | Toggle |
| Default instrument | `play.default-sound` | Left next, right previous |
| Default effect | `play.default-effect` | Left next, right previous |
| Low / Middle / High chord effect | `effect.low` / `effect.mid` / `effect.high` | Left next, right previous |
| Low note boundary / High note boundary | `effect.low-max` / `effect.high-min` | ±1 (0~127) |
| Effect note count | `effect.notes` | ±1 (1~10) |
| Effect time window | `effect.window-ms` | ±50 (20~2000) |
| Effect range | `effect.size` | ±1 (1~64) |
| Effect particle count | `effect.amount` | ±5 (0~300) |
| Auto play minimum volume | `auto.volume-min` | ±0.02 (0~1) |
| Piano idle time | `piano.lock-idle-seconds` | ±30 (0~3600) |
| Server-wide piano limit | `piano.max-placed` | ±1 (0~1000) |
| Default stage piano limit | `stage.default-max-pianos` | ±1 (0~1000) |
| Stage light bar limit | `stage.max-bars` | ±10 (10~1000) |
| Stage sparkle limit | `stage.max-ambient` | ±100 (100~5000) |
| NPC seat height offset | `npc.seat-offset` | ±0.05 (-2~2) |
| Piano model direction offset | `piano.model-yaw-offset` | ±90 (0~270) |
| ItemsAdder export | `resource-pack.itemsadder-export` | Toggle |
| ItemsAdder auto zip | `resource-pack.itemsadder-auto-zip` | Toggle |
| Star Music Player link | `smp.link` | Toggle |
| NPC default name tag | `npc.defaults.nametag` | Toggle |
| NPC default now-playing line | `npc.defaults.now-playing` | Toggle |
| NPC default name tag height | `npc.defaults.nametag-height` | ±0.1 (-1~3) |
| NPC default size | `npc.defaults.scale` | ±0.1 (0.25~4) |
| NPC default glow | `npc.defaults.glow` | Toggle |
| NPC default glow colour | `npc.defaults.glow-color` | Left next, right previous |
| Permission: piano.use to piano.bypass (14 buttons) | `permissions.use` to `permissions.bypass` | Left next, right previous (everyone, op, none) |

A change to an NPC default applies at once to the look of every NPC.
A change to a permission applies at once to players who are online.

## File-only settings

These keys are not on the settings screen, so edit them in `config.yml` and run `/piano reload`.

| Key |
|---|
| `general.language` |
| `update.check` |
| `update.notify-ops` |
| `npc.defaults.nametag-text` |
| `npc.defaults.hand` |
| `auto.midi-max-kb` |
| `auto.midi-max-notes` |

`piano.anvils` is managed with `/piano set` and `/piano unset`.
