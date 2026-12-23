# PianoStage

`piano.api.PianoStage` is the interface for one stage, since API version 3. It is obtained from `PianoAPI.stage(String)`, `PianoAPI.stageAt(Location)` or `PianoAPI.createStage(String, Location, Location)`. Changed values are saved at once, and every method must be called on the main thread.

## Methods

| Method | Returns | Description |
|---|---|---|
| `name()` | `String` | Stage name |
| `corner1()` | `Location` | Lowest corner of the box, block coordinates |
| `corner2()` | `Location` | Highest corner of the box, block coordinates, inclusive |
| `contains(Location location)` | `boolean` | `true` when the location is inside the stage |
| `get(String option)` | `String` | Option value<br>`null` for an unknown option |
| `set(String option, String value)` | `boolean` | Sets an option<br>`false` when the option or the value is not valid |
| `setAnchor(Location location)` | `void` | Moves the place the bars rise from<br>Low notes are on the left of the way the location faces |
| `playNote(int midi, int velocity, boolean melody)` | `void` | Shows the stage effects for one note<br>No sound |
| `remove()` | `void` | Removes the stage |

## Options

These are the names for the `option` argument of `get` and `set`, and numbers are also passed as strings. The behaviour and default of each option are in [Stages](../stages.en.md).

| Option | Value | Description |
|---|---|---|
| `bars` | `on`, `off` | Bars of light |
| `color` | `rainbow`, `part`, `single` | Bar color mode |
| `single` | Dye color name, for example `light_blue` | Color used when `color` is `single` |
| `height` | 1 to 32 | Bar height in blocks |
| `speed` | 1 to 40 | Bar speed in blocks per second |
| `width` | 1 to 32 | Width of the keyboard in blocks |
| `chord-notes` | 2 to 10 | Notes needed for a chord |
| `chord-ms` | 20 to 2000 | Time window of a chord in milliseconds |
| `chord-effect` | `none`, `random`, `sparkle`, `firework`, `beam`, `wave`, `flash` | Chord effect |
| `chord-sound` | `on`, `off` | Chord sound |
| `intensity` | 1 to 3 | Chord effect intensity |
| `who` | `players`, `npcs`, `both` | Performers the stage reacts to |
| `range` | 8 to 256 | Distance the bars are visible from, in blocks |
| `ambient` | `on`, `off`, `playing` | Ambient sparkles |
| `ambient-density` | 1 to 5 | Sparkle amount |
| `ambient-style` | `mixed`, `firefly`, `crit`, `glint` | Sparkle style |
| `max-pianos` | 0 to 1000, `default` | Limit of pianos inside the stage, 0 for no limit |

## Example

```java
PianoAPI piano = PianoAPI.get();
if (piano == null || piano.apiVersion() < 3) return;

Location c1 = player.getLocation().add(-10, 0, -10);
Location c2 = player.getLocation().add(10, 10, 10);
PianoStage stage = piano.createStage("main", c1, c2);
if (stage == null) return;

stage.set("color", "single");
stage.set("single", "light_blue");
stage.set("chord-effect", "firework");
stage.setAnchor(player.getLocation());
```
