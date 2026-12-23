# Events

The package is `piano.api.event`.
All of them are Bukkit events.
Listen with `@EventHandler`.
Events fire on the server main thread.

## List

| Event | When | Cancellable |
|---|---|---|
| `PianoNoteEvent` | Just before a note sounds | Yes |
| `PianoOpenEvent` | Just before the piano opens | Yes |
| `PianoCloseEvent` | After the piano has closed | No |
| `PianoSongStartEvent` | Just before a song starts | Yes |
| `PianoSongStopEvent` | After a song has ended or stopped | No |
| `PianoStageChordEvent` | Just before a stage shows its chord effect | Yes |

Cancellable events implement `Cancellable`.
Use `isCancelled()` and `setCancelled(boolean)`.

## PianoNoteEvent

Fires for notes typed on the piano, played by a song, sent through the API, or played by an NPC.
A cancelled note stays silent.

| Method | Returns | Description |
|---|---|---|
| `getPlayer()` | `Player` | Player who plays the note<br>`null` when the source is `NPC` |
| `getMidi()` | `int` | MIDI note number, 21 (A0) to 108 (C8) |
| `getInstrument()` | `String` | Instrument id, for example `grand` |
| `getVelocity()` | `int` | Velocity, 1 to 127<br>Always 127 for notes typed on the piano |
| `isSustain()` | `boolean` | `true` when the long ringing sample is used |
| `getSource()` | `Source` | Where the note comes from |
| `getNpc()` | `String` | Name of the NPC that plays the note<br>`null` when a player does<br>Since API version 2 |

### Source

The `PianoNoteEvent.Source` enum.

| Value | Description |
|---|---|
| `KEYBOARD` | Typed on the piano screen |
| `SONG` | Played by a song that follows a player |
| `API` | Played with `PianoAPI.playNote(Player, ...)` |
| `NPC` | Played by a piano NPC, since API version 2 |

### Not fired for

- Notes played with `PianoAPI.playNote(Location, ...)`
- Notes of a song started with `PianoAPI.playSong(Location, ...)`
- `PianoStage.playNote(...)`

## PianoOpenEvent

Fires when the piano is opened by command, piano item, placed piano or API.
A cancelled event keeps the piano closed.

| Method | Returns | Description |
|---|---|---|
| `getPlayer()` | `Player` | Player who opens the piano |

## PianoCloseEvent

Fires after the piano has closed and the inventory is back.

| Method | Returns | Description |
|---|---|---|
| `getPlayer()` | `Player` | Player who closed the piano |

## PianoSongStartEvent

Fires for a song played for a player, a song at a fixed location, or a song played by an NPC.
A cancelled song does not start.

| Method | Returns | Description |
|---|---|---|
| `getPlayer()` | `Player` | Player the song plays for<br>`null` for a song at a fixed location |
| `getLocation()` | `Location` | Fixed location, a copy<br>`null` for a song that follows a player |
| `getSong()` | `String` | Song name |

For an NPC's song the player is `null`.
For an NPC's song the location is where the NPC stands.

## PianoSongStopEvent

Fires when a song has played to its end.
It also fires when a song is stopped, replaced by another song, or its player leaves.

| Method | Returns | Description |
|---|---|---|
| `getPlayer()` | `Player` | Player the song played for<br>`null` for a song at a fixed location |
| `getLocation()` | `Location` | Fixed location, a copy<br>`null` for a song that followed a player |
| `getSong()` | `String` | Song name |
| `isFinished()` | `boolean` | `true` when the song played to its end<br>`false` when it was cut short |

## PianoStageChordEvent

Since API version 3.
Fires when enough notes for a chord land together on a stage.
A cancelled event shows no chord effect.

| Method | Returns | Description |
|---|---|---|
| `getStage()` | `PianoStage` | Stage the chord landed on |
| `getEffect()` | `String` | Effect about to show<br>One of `sparkle`, `firework`, `beam`, `wave`, `flash` |
| `getMidi()` | `int` | Average MIDI note of the chord |

- When the stage's `chord-effect` is `random`, `getEffect()` is the effect that was picked.
- The event does not fire when `chord-effect` is `none`.
- Notes sent with `PianoStage.playNote(...)` count toward a chord.
- `/piano stage test` does not fire this event.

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
