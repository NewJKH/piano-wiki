# Stages

A stage is a box area in a world.
Playing inside a stage uses the stage's effects instead of the player's effect.
Sound made inside a stage is heard only by players inside it.

| Item | Value |
|---|---|
| Permission | `piano.stage` (default OP) |
| Storage | `plugins/Piano/stages/<name>.yml` |
| Name | Letters, digits, underscore, 1–16 characters |

## Effects

- Each note raises a light bar above its key position, with low notes on the player's left.
- A harder note makes a longer bar that rises higher.
- A chord triggers the chord effect.
- The bars rise above a placed piano inside the stage, or from the centre line of the stage floor when there is none.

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

- The centre is the placed piano in view, or the nearest piano within 16 blocks when none is in view.
- The radius is an integer from 2 to 64.
- The box extends by the radius to the sides, front and back, and by the radius (at least 8) above the piano.
- `/piano stage create <name>` without pos1 and pos2 uses radius 8.

### Coordinates

Works from the console.

```text
/piano stage create <name> <world> <x1> <y1> <z1> <x2> <y2> <z2>
```

### GUI and wand

1. Type `/piano admin`.
2. Click "Stages".
3. Click "New stage".
4. Type the stage name in chat.
5. Left-click the first corner block with the wand.
6. Right-click the second corner block.

The wand disappears when the stage is created.
The wand is not given when the inventory has no free slot.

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
| `max-pianos` | 0–1000, default | default | Pianos that can be placed inside the stage |

| Value | Meaning |
|---|---|
| `color rainbow` | Rainbow by pitch |
| `color part` | Melody yellow, accompaniment sky blue |
| `color single` | One colour |
| `ambient on` | While someone is inside the stage |
| `ambient playing` | Only while playing, stops 5 seconds after the last note |
| `who` | The excluded side gets the performer's own effect |

## Chord effects

The effect triggers when `chord-notes` notes arrive within `chord-ms`.

| Value | Contents |
|---|---|
| `none` | None |
| `random` | One of the five below per chord |
| `sparkle` | Sparkles across the whole stage box |
| `firework` | Fireworks above the key line, no sound |
| `beam` | Light beams from the top of the stage to the floor |
| `wave` | Coloured dust crossing the stage along the key line |
| `flash` | Flash |

`intensity` raises the count of `firework` and `beam` and the particle amount of `wave` and `flash`.

## Sparkle amount

`ambient-density` applies to both the `sparkle` chord effect and the ambient sparkles.

- The amount is proportional to the stage volume.
- At `ambient-density` 3 the ambient sparkles are about 1 per second per 100 blocks of volume, and a chord starts at twice that.
- Chord sparkles last about 2 seconds and fade during the last second.
- Another chord during the sparkles only extends the time.
- Sparkles appear only in air blocks inside the stage.
- No sparkles are made when nobody is inside the stage.

| Key | Values | Default | Description |
|---|---|---|---|
| `stage.max-ambient` | 100–5000 | 1200 | Cap on sparkles one stage makes per second |
| `stage.max-bars` | 10–1000 | 150 | Cap on light bars alive at once in one stage |

`/piano stage info <name>` shows the calculated sparkle amount of that stage.

## Hearing and visibility

| Position | Sound made inside the stage | Stage effects |
|---|---|---|
| Inside the stage | Same volume at any distance | Visible |
| Outside the stage | Not heard | Not visible |

- Being inside is decided by the position at the moment the sound plays.
- The sound plays 1.5 blocks from the listener's head toward the piano.
- The rule applies to player playing, auto play and NPC playing.
- The NPC `range` setting is not used inside a stage.
- The area includes the blocks of both corners.
- Audience seats inside the area count as inside the stage.

## Piano limit

| Item | Values | Default | Description |
|---|---|---|---|
| Stage option `max-pianos` | 0–1000, default | default | Placed pianos inside this stage, 0 means no limit |
| `stage.default-max-pianos` | 0 or more | 0 | Value used when `max-pianos` is `default`, 0 means no limit |
| `piano.max-placed` | 0 or more | 0 | Server-wide limit, applied separately |

A piano is not placed in a stage that has reached its limit.

## Light bar position

- The position is set automatically when the stage is created.
- `/piano stage anchor <name>` moves it to your position, with the low end on the left of your view direction.
- Removing the piano the bars rose from sets the position again.
- Deleting the `anchor` block in the stage file and running `/piano reload` sets the position automatically again.

The stage file keys are in [stages](config/stages.en.md).
Values edited in a stage file are read when the server starts and when `/piano reload` is run.
