# PianoAPI

`piano.api.PianoAPI` is the interface for notes, songs, the piano screen, NPCs and stages. Every method must be called on the main thread, and how to get the instance is in [API getting started](getting-started.en.md).

## Values

| Item | Value |
|---|---|
| Note | MIDI number 21 (A0) to 108 (C8), 60 is middle C |
| Velocity | 1 to 127, other values are clamped to 1 to 127 |
| Instrument id | A value from `instruments()`, for example `grand`, `felt`, `handpan` |
| Song name | A value from `songs()` |

## Notes and sessions

| Method | Returns | Description |
|---|---|---|
| `playNote(Player player, int midi, String instrument, int velocity, boolean sustain)` | `boolean` | Plays one note at the player's position<br>Fires `PianoNoteEvent` with source `API`<br>`instrument` `null` uses the player's instrument<br>`sustain` `true` plays a long ringing note<br>`false` when the note or instrument is out of range<br>`false` when a listener cancels the event |
| `playNote(Location location, int midi, String instrument, int velocity, boolean sustain)` | `boolean` | Plays one note at a location<br>No event<br>`instrument` `null` uses the server default<br>`false` when the note or instrument is out of range |
| `instrumentOf(Player player)` | `String` | Instrument the player has chosen<br>Server default when none was chosen |
| `setInstrument(Player player, String instrument)` | `boolean` | Sets and saves the player's instrument<br>`false` for an unknown id |
| `session(Player player)` | `PianoSession` | Snapshot of the player's open piano<br>`null` when it is closed |

A note played inside a stage is heard only by players inside that stage.

### PianoSession

The immutable record returned by `session(Player)`, a snapshot at the time of the call.

```java
public record PianoSession(String instrument, String effect, int octave, boolean sustain) {}
```

| Method | Returns | Description |
|---|---|---|
| `instrument()` | `String` | Instrument id in use |
| `effect()` | `String` | Particle effect id in use, `none` when off |
| `octave()` | `int` | Octave shift of the keyboard, -2 to 1 |
| `sustain()` | `boolean` | `true` while sustain is on |

## Songs

| Method | Returns | Description |
|---|---|---|
| `playSong(Player player, String song)` | `boolean` | Starts a song for a player<br>Sounds with the player's instrument and follows the player<br>Replaces a song already playing<br>`false` when there is no such song<br>`false` when a listener cancels `PianoSongStartEvent` |
| `stopSong(Player player)` | `boolean` | Stops the player's song<br>`false` when none was playing |
| `songOf(Player player)` | `String` | Name of the song the player is playing<br>`null` when none |
| `playSong(Location location, String song, String instrument)` | `UUID` | Starts a song at a fixed location<br>`instrument` `null` uses the server default<br>Returns a handle for `stopSong(UUID)`<br>`null` when it did not start |
| `stopSong(UUID handle)` | `boolean` | Stops a song started with `playSong(Location, String, String)`<br>`false` when it was not playing |

A song at a fixed location does not fire `PianoNoteEvent`; only `PianoSongStartEvent` and `PianoSongStopEvent` fire.

## Pianos

| Method | Returns | Description |
|---|---|---|
| `open(Player player)` | `boolean` | Opens the piano for a player<br>`false` when it was already open<br>`false` when a listener cancels `PianoOpenEvent` |
| `close(Player player)` | `boolean` | Closes the player's piano<br>`false` when it was not open |
| `isOpen(Player player)` | `boolean` | `true` while the piano is open |

## NPCs

Since API version 2. The methods of the NPC object are in [PianoNPC](npc.en.md).

| Method | Returns | Description |
|---|---|---|
| `npcs()` | `List<PianoNPC>` | Every piano NPC |
| `npc(String name)` | `PianoNPC` | NPC with this name<br>`null` when none |
| `createNpc(String name, Location location, String skin)` | `PianoNPC` | Creates an NPC at the location<br>The NPC faces the way the location faces<br>`name` is 1 to 16 Hangul syllables, letters, digits or underscores<br>`skin` is the player name whose skin to show, `null` for the default look<br>`null` when the name is taken or a value is not valid |
| `playTogether(java.util.Collection<PianoNPC> npcs)` | `int` | Sends several NPCs to their pianos and starts them on the same tick once the last one is seated<br>Returns how many took a free piano |

## Stages

Since API version 3. The methods of the stage object are in [PianoStage](stage.en.md).

| Method | Returns | Description |
|---|---|---|
| `stages()` | `List<PianoStage>` | Every stage |
| `stage(String name)` | `PianoStage` | Stage with this name<br>`null` when none |
| `stageAt(Location location)` | `PianoStage` | Stage that holds the location<br>`null` when none |
| `createStage(String name, Location corner1, Location corner2)` | `PianoStage` | Creates a stage between two corners in the same world<br>`name` is 1 to 16 letters, digits or underscores<br>The light bars rise above a piano inside the stage<br>`null` when the name is taken or a value is not valid |

## Info

| Method | Returns | Description |
|---|---|---|
| `static get()` | `PianoAPI` | The API<br>`null` when the Piano plugin is not enabled |
| `apiVersion()` | `int` | `API_VERSION` of the installed plugin |
| `instruments()` | `List<String>` | Instrument ids, in the order the piano cycles through them |
| `instrumentName(String instrument)` | `String` | Display name of an instrument<br>`null` for an unknown id |
| `songs()` | `List<String>` | Names of the songs that are ready to play, sorted |
| `songLength(String song)` | `long` | Song length in milliseconds<br>`-1` when there is no such song |

The constant `int API_VERSION = 5` is the API version of the jar used at compile time, and `apiVersion()` returns the version installed on the server.
