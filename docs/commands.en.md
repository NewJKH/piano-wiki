# Commands

Every command starts with `/piano`, and `/piano` requires `piano.use`. The Permission column is the permission checked in addition to `piano.use`. `<>` is a required value and `[]` is an optional value. With another player in `[player]`, `piano.others` is checked instead of the command's own permission; the rule is in [Permissions](permissions.en.md).

## Player

| Command | Permission | Description |
|---|---|---|
| `/piano` | | Opens the piano |
| `/piano open [player]` | | Opens the piano |
| `/piano close [player]` | | Closes the piano |
| `/piano sound [name] [player]` | `piano.sound` | Changes the instrument. Without a name, lists the instruments |
| `/piano effect [name] [player]` | `piano.effect` | Changes the effect. Without a name, lists the effects |
| `/piano sustain [player]` | `piano.sustain` | Turns sustain on or off |
| `/piano item [player]` | `piano.item` | Gives the piano item |

Instrument and effect names are in [Playing](playing.en.md).

## Auto play

| Command | Permission | Description |
|---|---|---|
| `/piano auto <song> [player]` | `piano.auto` | Plays a song automatically |
| `/piano auto stop [player]` | `piano.auto` | Stops auto play |

Adding songs and the song name rules are in [Auto play](auto-play.en.md).

## Placing

| Command | Permission | Description |
|---|---|---|
| `/piano model [player]` | `piano.place` | Gives the placeable piano item. For another player `piano.others` is needed as well |
| `/piano place <world> <x> <y> <z> [south\|west\|north\|east]` | `piano.place` | Places a piano at the coordinates. The direction is the way the keyboard faces. Default south. Works from the console and command blocks |
| `/piano remove` | `piano.place` | Removes the placed piano you look at. Within 6 blocks. The item is not returned |

## Anvil

| Command | Permission | Description |
|---|---|---|
| `/piano set [x y z]` | `piano.anvil` | Marks the anvil you look at, or the anvil at the coordinates, as a piano |
| `/piano unset [x y z]` | `piano.anvil` | Unmarks the anvil |

## NPC

`/piano npc` alone shows the help. The behaviour of each command is in [NPCs](npcs.en.md).

| Command | Permission | Description |
|---|---|---|
| `/piano npc create <name> [skin]` | `piano.npc` | Creates an NPC where you stand. In front of the placed piano you look at, if any |
| `/piano npc create <name> <skin\|-> <world> <x> <y> <z> [direction]` | `piano.npc` | Creates it at coordinates. The direction is a yaw value. Works from the console |
| `/piano npc remove <name>` | `piano.npc` | Deletes it |
| `/piano npc move <name>` | `piano.npc` | Changes its own spot to where you stand |
| `/piano npc sit <name>` | `piano.npc` | Switches between sitting and standing |
| `/piano npc list` | `piano.npc` | List |
| `/piano npc song <name> <song>` | `piano.npc` | Song to play |
| `/piano npc part <name> <all\|acc\|melody>` | `piano.npc` | Part to play. In Korean 전체, 반주, 메인 |
| `/piano npc part <name> range <from> [to]` | `piano.npc` | Plays only a section of the song. Seconds or min:sec. In Korean 부분 |
| `/piano npc instrument <name> <instrument>` | `piano.npc` | Instrument |
| `/piano npc effect <name> <effect>` | `piano.npc` | Chord effect |
| `/piano npc range <name> <blocks>` | `piano.npc` | Distance the sound carries. 1 to 256 |
| `/piano npc volume <name> <5~100>` | `piano.npc` | Volume (%) |
| `/piano npc play <name...\|all>` | `piano.npc` | Walks to the nearest free placed piano and starts playing. Several names start at the same moment |
| `/piano npc stop <name...\|all>` | `piano.npc` | Stops playing |
| `/piano npc loop <name> [on\|off]` | `piano.npc` | Loop. Without a value it toggles |
| `/piano npc radius <name> <blocks\|default>` | `piano.npc` | Piano search radius. 1 to 64 |
| `/piano npc piano <name> [clear]` | `piano.npc` | Pins it to the placed piano you look at. clear removes the pin |
| `/piano npc home <name> [on\|off\|default]` | `piano.npc` | Return to its own spot after playing. Without a value it toggles |

## Stage

`/piano stage` alone shows the help. Option names and values are in [Stage files](config/stages.en.md).

| Command | Permission | Description |
|---|---|---|
| `/piano stage pos1` | `piano.stage` | Marks where you stand as the first corner |
| `/piano stage pos2` | `piano.stage` | Marks where you stand as the second corner |
| `/piano stage create <name>` | `piano.stage` | Creates a stage from pos1 and pos2 |
| `/piano stage create <name> <radius>` | `piano.stage` | Creates it around the placed piano you look at, or the nearest one. Radius 2 to 64 |
| `/piano stage create <name> <world> <x1> <y1> <z1> <x2> <y2> <z2>` | `piano.stage` | Creates it from coordinates. Works from the console |
| `/piano stage list` | `piano.stage` | List |
| `/piano stage info <name>` | `piano.stage` | Area, number of pianos, every option value |
| `/piano stage remove <name>` | `piano.stage` | Deletes it |
| `/piano stage anchor <name>` | `piano.stage` | Moves the light bar position to where you stand and face |
| `/piano stage set <name> <option> <value>` | `piano.stage` | Changes an option |
| `/piano stage test <name>` | `piano.stage` | Shows a scale and the chord effect once, without sound |

## Admin

| Command | Permission | Description |
|---|---|---|
| `/piano admin` | `piano.admin` | Opens the [admin screen](admin-gui.en.md). In game only |
| `/piano reload` | `piano.reload` | Reads `config.yml`, the placed pianos, the stage files, the NPC files, the language files and the `songs` folder again |
| `/piano iaexport` | `piano.place` | Exports the resource pack to the ItemsAdder folder again |
| `/piano debug` | `piano.admin` | Turns the debug log on or off. It writes input and effects to the console |
