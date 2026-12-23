# Events

The events are Bukkit events in the `piano.api.event` package and are received with an `@EventHandler` listener. All of them fire on the main thread.

## List

| Event | When | Cancellable |
|---|---|---|
| `PianoNoteEvent` | Just before a note sounds | Yes |
| `PianoOpenEvent` | Just before the piano opens | Yes |
| `PianoCloseEvent` | After the piano has closed | No |
| `PianoSongStartEvent` | Just before a song starts | Yes |
| `PianoSongStopEvent` | After a song has ended or stopped | No |
| `PianoStageChordEvent` | Just before a stage shows its chord effect | Yes |

Cancellable events implement `Cancellable` and use `isCancelled()` and `setCancelled(boolean)`.

## PianoNoteEvent

Fires just before each note sounds: notes typed on the keys, played by a song, sent through the API, or played by an NPC. A cancelled note does not sound.

| Method | Returns | Description |
|---|---|---|
| `getPlayer()` | `Player` | Player who plays the note<br>`null` when the source is `NPC` |
| `getMidi()` | `int` | MIDI note number, 21 (A0) to 108 (C8) |
| `getInstrument()` | `String` | Instrument id, for example `grand` |
| `getVelocity()` | `int` | Velocity, 1 to 127<br>Always 127 for notes typed on the piano |
| `isSustain()` | `boolean` | `true` for a long ringing note |
| `getSource()` | `Source` | Where the note comes from |
| `getNpc()` | `String` | Name of the NPC that plays the note<br>`null` when a player does<br>Since API version 2 |

### Source

`PianoNoteEvent.Source` is the enum for where a note comes from, returned by `getSource()`.

| Value | Description |
|---|---|
| `KEYBOARD` | Typed on the piano screen |
| `SONG` | Played by a song that follows a player |
| `API` | Played with `PianoAPI.playNote(Player, ...)` |
| `NPC` | Played by a piano NPC, since API version 2 |

### Not fired for

The event does not fire for notes with neither a player nor an NPC: notes played with `PianoAPI.playNote(Location, ...)`, notes of a song played with `PianoAPI.playSong(Location, ...)`, and `PianoStage.playNote(...)`.

## PianoOpenEvent

Fires however the piano is opened: command, piano item, placed piano, marked anvil or API. When cancelled, the piano does not open.

| Method | Returns | Description |
|---|---|---|
| `getPlayer()` | `Player` | Player who opens the piano |

## PianoCloseEvent

Fires after the piano has closed and the inventory is restored.

| Method | Returns | Description |
|---|---|---|
| `getPlayer()` | `Player` | Player who closed the piano |

## PianoSongStartEvent

Fires just before a song starts: a song played for a player, a song at a fixed location, or a song played by an NPC. When cancelled, the song does not start. For an NPC's song the event fires after the NPC is seated at its piano, `getPlayer()` is `null` and `getLocation()` is the NPC's location. When cancelled, the NPC releases the piano.

| Method | Returns | Description |
|---|---|---|
| `getPlayer()` | `Player` | Player the song plays for<br>`null` for a song at a fixed location |
| `getLocation()` | `Location` | Fixed location, a copy<br>`null` for a song that follows a player |
| `getSong()` | `String` | Song name |

## PianoSongStopEvent

Fires when a song has played to its end, is stopped, is replaced by another song, or its player leaves. `isFinished()` is `true` when it played to its end.

| Method | Returns | Description |
|---|---|---|
| `getPlayer()` | `Player` | Player the song played for<br>`null` for a song at a fixed location |
| `getLocation()` | `Location` | Fixed location, a copy<br>`null` for a song that followed a player |
| `getSong()` | `String` | Song name |
| `isFinished()` | `boolean` | `true` when the song played to its end<br>`false` when it was cut short |

## PianoStageChordEvent

Since API version 3. Fires when the chord condition is met on a stage, and when cancelled, the chord effect is not shown.

| Method | Returns | Description |
|---|---|---|
| `getStage()` | `PianoStage` | Stage the chord landed on |
| `getEffect()` | `String` | Effect about to show<br>One of `sparkle`, `firework`, `beam`, `wave`, `flash` |
| `getMidi()` | `int` | Average MIDI note of the chord |

When `chord-effect` is `random`, `getEffect()` returns the effect that was picked, and when it is `none` the event does not fire. Notes sent with `PianoStage.playNote(...)` count toward a chord, and `/piano stage test` does not fire the event.

## Registering a listener

```java
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.plugin.java.JavaPlugin;
import piano.api.event.PianoNoteEvent;

public final class MyPlugin extends JavaPlugin implements Listener {
  @Override
  public void onEnable() {
    getServer().getPluginManager().registerEvents(this, this);
  }

  @EventHandler
  public void onNote(PianoNoteEvent e) {
    if (e.getMidi() > 96) e.setCancelled(true);
  }
}
```
