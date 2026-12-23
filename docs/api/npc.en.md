# PianoNPC

`piano.api.PianoNPC` is the interface for one piano NPC, since API version 2. It is obtained from `PianoAPI.npc(String)` or `PianoAPI.createNpc(String, Location, String)`. Changed values are saved at once, and every method must be called on the main thread.

## Methods

| Method | Returns | Description |
|---|---|---|
| `getName()` | `String` | NPC name |
| `getLocation()` | `Location` | Where the NPC currently is, a copy<br>The seat at the piano after it has walked there |
| `getSkin()` | `String` | Player name whose skin is shown<br>`null` for the default look |
| `getSong()` | `String` | Song to play<br>`null` when none is set |
| `setSong(String song)` | `boolean` | Sets the song<br>`false` when there is no such song<br>Restarts with the new song when it was playing |
| `getPart()` | `Part` | Part the NPC plays |
| `setPart(Part part)` | `void` | Sets `ALL`, `ACCOMPANIMENT` or `MELODY`<br>`RANGE` is ignored |
| `setPartRange(long startMs, long endMs)` | `void` | Plays only the notes from `startMs` to `endMs` of the song<br>`endMs` 0 or less means to the end<br>Sets the part to `RANGE` |
| `getRangeStart()` | `long` | Range start in milliseconds |
| `getRangeEnd()` | `long` | Range end in milliseconds<br>0 means to the end |
| `getRange()` | `double` | How far the NPC is heard, in blocks |
| `setRange(double blocks)` | `void` | Hearing distance, clamped to 1 to 256 |
| `getVolume()` | `double` | Volume, 0.05 to 1.0 |
| `setVolume(double volume)` | `void` | Volume, clamped to 0.05 to 1.0 |
| `getInstrument()` | `String` | Instrument id |
| `setInstrument(String instrument)` | `boolean` | Sets the instrument<br>`false` for an unknown id |
| `getEffect()` | `String` | Particle effect id<br>`none` when off |
| `setEffect(String effect)` | `boolean` | Sets the effect<br>`false` for an unknown id |
| `isLoop()` | `boolean` | Whether the song loops |
| `setLoop(boolean loop)` | `void` | Turns looping on or off |
| `getPiano()` | `Location` | Centre of the placed piano the NPC holds<br>The pinned piano when it holds none<br>`null` when there is neither<br>Since API version 5 |
| `setPiano(Location piano)` | `boolean` | Pins the NPC to the placed piano at that block<br>`null` removes the pin<br>`false` when no placed piano is at the block<br>Since API version 5 |
| `play()` | `boolean` | Walks to a free placed piano within the search radius, sits down and plays from the beginning of its part<br>`false` when no song is set<br>`false` when the song file is missing<br>`false` when no free piano is in the radius |
| `stop()` | `boolean` | Stops playing<br>`false` when it was not playing |
| `isPlaying()` | `boolean` | `true` while playing |
| `remove()` | `void` | Removes the NPC for good |
| `getLook(String option)` | `String` | Appearance value in effect<br>The `npc.defaults` value of `config.yml` when the NPC has none of its own<br>`null` for an unknown option<br>Since API version 4 |
| `setLook(String option, String value)` | `boolean` | Sets an appearance value<br>`"default"` or `null` goes back to `npc.defaults`<br>`false` when the value does not fit<br>Since API version 4 |

## Part

`PianoNPC.Part` is the enum for the part an NPC plays. `RANGE` is set only with `setPartRange(long, long)`.

| Value | Description |
|---|---|
| `ALL` | Every note |
| `ACCOMPANIMENT` | Everything except the melody |
| `MELODY` | The melody only |
| `RANGE` | Every note between two times, set with `setPartRange(long, long)` |

## Appearance options

These are the names for the `option` argument of `getLook` and `setLook`, and every value is a string. A successful `setLook` respawns the NPC entity.

| Option | Value | Description |
|---|---|---|
| `nametag` | `true`, `false` | Name tag above the head |
| `nametag-text` | Text, up to 256 characters | Name tag text<br>`{name}` is the NPC name<br>Colors use & codes or MiniMessage<br>`\n` breaks the line |
| `nametag-height` | -1 to 3 | Height of the name tag above the head, in blocks |
| `now-playing` | `true`, `false` | Song title line under the name tag while playing |
| `scale` | 0.25 to 4 | Body scale |
| `glow` | `true`, `false` | Glowing outline |
| `glow-color` | Color name, for example `white`, `yellow`, `gold`, `red`, `aqua` | Glow color |
| `hand` | Item name, empty string for an empty hand | Item held in the hand |

## Example

```java
PianoAPI piano = PianoAPI.get();
if (piano == null || piano.apiVersion() < 5) return;

PianoNPC npc = piano.createNpc("pianist", player.getLocation(), null);
if (npc == null) return;

npc.setSong("twinkle");
npc.setPart(PianoNPC.Part.ALL);
npc.setInstrument("felt");
npc.setRange(32);
npc.setLoop(true);
npc.setLook("glow", "true");
if (!npc.play()) {
    // No free placed piano within the search radius.
}
```
