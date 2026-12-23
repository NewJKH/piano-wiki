# Stage files

Each stage is saved in one file, `plugins/Piano/stages/<name>.yml`, and the file name is the stage name. A name is 1–16 letters, digits or underscores. Values changed by commands or on the `/piano admin` screen are saved to this file as well.

## Applying changes

Edited, added and deleted files are applied with `/piano reload`, and only changed files are read again. A new file becomes a stage, and the stage of a deleted file is removed. Invalid values are rolled back and logged to the console. A file with a coordinate that is not a whole number, or one that fails YAML parsing, keeps its previous settings.

## Area

The area keys below are required when a stage is created from a file. Without them no stage is created, and it is logged to the console. The blocks of both corners are inside the area.

| Key | Values | Description |
|---|---|---|
| `world` | world name | World of the stage |
| `x1`, `y1`, `z1` | whole number | Block coordinates of the first corner |
| `x2`, `y2`, `z2` | whole number | Block coordinates of the second corner |

## Light bar position

| Key | Values | Description |
|---|---|---|
| `anchor.x`, `anchor.y`, `anchor.z` | number | Place the light bars rise from. The middle of the keyboard line |
| `anchor.dx`, `anchor.dz` | number | Direction from low notes to high notes |

With the `anchor` section deleted, the position is set again automatically: above a piano placed in the stage, or the middle of the stage floor when there is no piano.

## Options

| Key | Values | Default | Description |
|---|---|---|---|
| `bars` | on, off | on | Light bar for each note |
| `color` | rainbow, part, single | rainbow | Bar colour mode. rainbow is by pitch, part is melody and accompaniment, single is one colour |
| `single` | dye colour name | light_blue | Colour when `color` is `single`. Examples: white, pink, yellow, lime |
| `height` | 1~32 | 6 | Height the bars rise to (blocks) |
| `speed` | 1~40 | 8 | Speed of the bars (blocks per second) |
| `width` | 1~32 | 5 | Width the 88 keys are spread over (blocks) |
| `chord-notes` | 2~10 | 3 | Number of notes needed for the chord effect |
| `chord-ms` | 20~2000 | 200 | Time window for those notes (ms) |
| `chord-effect` | none, random, sparkle, firework, beam, wave, flash | sparkle | Chord effect |
| `chord-sound` | on, off | off | Adds a chime to the chord effect |
| `intensity` | 1~3 | 2 | Strength of the chord effect |
| `who` | players, npcs, both | both | Performers the stage effects react to |
| `range` | 8~256 | 64 | Distance the light bars are visible from (blocks) |
| `ambient` | on, off, playing | off | Ambient sparkles. on is while someone is inside, playing is while someone plays |
| `ambient-density` | 1~5 | 3 | Amount of sparkles |
| `ambient-style` | mixed, firefly, crit, glint | mixed | Style of the sparkles |
| `max-pianos` | 0~1000, default | default | Piano limit inside the stage. 0 means no limit. default uses `stage.default-max-pianos` |

`stage.default-max-pianos` is in [config.yml](config-yml.en.md), and the behaviour of each option is in [Stages](../stages.en.md).

## Example

`plugins/Piano/stages/main.yml`

```yaml
world: world
x1: 100
y1: 64
z1: -20
x2: 120
y2: 76
z2: 0

anchor:
  x: 110.5
  y: 65.6
  z: -9.5
  dx: 1.0
  dz: 0.0

bars: on
color: rainbow
single: light_blue
height: 6
speed: 8
width: 5
chord-notes: 3
chord-ms: 200
chord-effect: sparkle
chord-sound: off
intensity: 2
who: both
range: 64
ambient: off
ambient-density: 3
ambient-style: mixed
max-pianos: default
```

## Old file

A `stages.yml` from before 0.18.0 is converted to `stages/<name>.yml` on server start, and the original is kept as `stages.yml.bak`. It is not converted when the `stages/` folder already exists.
