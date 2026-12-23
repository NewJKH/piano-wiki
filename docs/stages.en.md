# Stages

A stage is a box area in a world. Playing inside it shows the stage's effects instead of the player's effect, and the sound is heard only by players inside the stage. Creating and editing stages requires `piano.stage` (default OP). A stage name is 1–16 letters, digits or underscores, and each stage is saved in one file, `plugins/Piano/stages/<name>.yml`.

## Effects

Each note played inside a stage raises a light bar above its key position. Lower notes rise further to the player's left, and a harder note makes a longer bar that rises higher. A chord also triggers the chord effect. The bars rise above a placed piano inside the stage, or from the centre line of the stage floor when there is none.

## Creating

### Two corners

1. Stand at one corner and type `/piano stage pos1`.
2. Stand at the opposite corner and type `/piano stage pos2`.
3. Type `/piano stage create main`.

If the two corners differ by less than 4 blocks in height, 8 blocks are added upward.

### Around a placed piano

```text
/piano stage create <name> <radius>
```

The stage is centred on the placed piano in view, or on the nearest piano within 16 blocks when none is in view. The radius is an integer from 2 to 64. The box extends by the radius to the sides, front and back, and by the radius (at least 8) above the piano. `/piano stage create <name>` without pos1 and pos2 uses radius 8.

### Coordinates

```text
/piano stage create <name> <world> <x1> <y1> <z1> <x2> <y2> <z2>
```

This form takes the world and the coordinates of two corners, and also runs from the console.

### GUI and wand

1. Type `/piano admin`.
2. Click "Stages".
3. Click "New stage".
4. Type the stage name in chat.
5. Left-click the first corner block with the wand you receive.
6. Right-click the second corner block.

The wand disappears when the stage is created. It is not given when the inventory has no free slot.

## Commands

| Command | Description |
|---|---|
| `/piano stage list` | Stage list |
| `/piano stage info <name>` | Area, piano count, all option values |
| `/piano stage remove <name>` | Delete |
| `/piano stage anchor <name>` | Moves the light bar position to your position and direction |
| `/piano stage set <name> <option> <value>` | Changes an option |
| `/piano stage test <name>` | Shows a scale and one chord effect without sound |

## Options

```text
/piano stage set main chord-effect firework
```

| Option | Values | Default | Description |
|---|---|---|---|
| `bars` | on, off | on | Light bar per note |
| `color` | rainbow, part, single | rainbow | Bar colour mode |
| `single` | Dye colour name | light_blue | Colour when `color` is `single` |
| `height` | 1–32 | 6 | Bar rise height (blocks) |
| `speed` | 1–40 | 8 | Bar rise speed (blocks/second) |
| `width` | 1–32 | 5 | Width the 88 keys spread over (blocks) |
| `chord-notes` | 2–10 | 3 | Notes required for a chord |
| `chord-ms` | 20–2000 | 200 | Time the notes must arrive in (ms) |
| `chord-effect` | none, random, sparkle, firework, beam, wave, flash | sparkle | Chord effect |
| `chord-sound` | on, off | off | Adds one chime sound to the chord effect |
| `intensity` | 1–3 | 2 | Chord effect strength |
| `who` | players, npcs, both | both | Performers the stage effects react to |
| `range` | 8–256 | 64 | Distance the light bars are visible at (blocks) |
| `ambient` | on, off, playing | off | Sparkles that float regardless of chords |
| `ambient-density` | 1–5 | 3 | Sparkle amount |
| `ambient-style` | mixed, firefly, crit, glint | mixed | Sparkle type |
| `max-pianos` | 0–1000, default | default | Limit on pianos placed inside the stage |

With `color` at `rainbow` the bars are rainbow-coloured by pitch, with `part` the melody is yellow and the accompaniment sky blue, and with `single` they are one colour. With `ambient` at `on` sparkles float while someone is inside the stage, and with `playing` they float only during playing and stop 5 seconds after the last note. A performer on the side excluded by `who` gets their own effect instead of the stage effects.

## Chord effects

The chord effect triggers when `chord-notes` notes arrive within `chord-ms`. Raising `intensity` increases the count of `firework` and `beam` and the particle amount of `wave` and `flash`.

| Value | Contents |
|---|---|
| `none` | None |
| `random` | One of the five below per chord |
| `sparkle` | Sparkles across the whole stage box |
| `firework` | Fireworks above the key line, no sound |
| `beam` | Light beams from the top of the stage to the floor |
| `wave` | Coloured dust crossing the stage along the key line |
| `flash` | Flash |

## Sparkle amount

`ambient-density` applies to both the `sparkle` chord effect and the ambient sparkles, and the amount is proportional to the stage volume. Sparkles are reduced with this value and the caps below, and `/piano stage info <name>` shows the sparkle amount of that stage.

| Key | Values | Default | Description |
|---|---|---|---|
| `stage.max-ambient` | 100–5000 | 1200 | Cap on sparkles one stage makes per second |
| `stage.max-bars` | 10–1000 | 150 | Cap on light bars alive at once in one stage |

## Hearing and visibility

Sound made inside a stage is heard by everyone inside the stage at the same volume at any distance, and is not heard outside. Stage effects are also visible only inside the stage. The rule applies to player playing, auto play and NPC playing, and the NPC `range` setting is not used inside a stage.

An audience area inside the stage area hears it too. The area includes the blocks of both corners.

## Piano limit

A piano is not placed in a stage that has reached its limit.

| Item | Values | Default | Description |
|---|---|---|---|
| Stage option `max-pianos` | 0–1000, default | default | Placed pianos inside this stage, 0 means no limit |
| `stage.default-max-pianos` | 0 or more | 0 | Value used when `max-pianos` is `default`, 0 means no limit |
| `piano.max-placed` | 0 or more | 0 | Server-wide limit, applied separately |

## Light bar position

The light bar position is set automatically when the stage is created. `/piano stage anchor <name>` moves it to your position, with low notes on the left of your view direction. It is set automatically again when the `anchor` section is deleted from the stage file and `/piano reload` is run, or when the piano the bars rose from is removed.

The stage file keys are in [stages](config/stages.en.md). A stage file edited by hand is applied with `/piano reload`.
