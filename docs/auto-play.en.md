# Auto play and MIDI

## songs folder

Put `.mid` or `.midi` files in `plugins/Piano/songs/`.
Run `/piano reload` in game and the MIDI files are added to the server.
The `songs` folder is read when the server starts and when `/piano reload` is run.

| Action | Result |
|---|---|
| File added | Converted and added to the song list |
| File changed | Converted again |
| File deleted | Removed from the song list |

The only bundled song is `twinkle`, added only when the `songs` folder is first created.

## Song names

| Rule | Example |
|---|---|
| File name without the extension | `twinkle.mid` → `twinkle` |
| Spaces become `_` | `my song.mid` → `my_song` |
| Subfolders give `folder/name` | `songs/classic/twinkle.mid` → `classic/twinkle` |

If two files give the same name, only one is registered.

## Conversion rules

- All tracks are merged into one.
- The drum channel (10) is dropped.
- Tempo changes are applied.
- Notes played while the sustain pedal (CC64) is down and notes held for 0.6 seconds or more are long notes, and all others are short notes.
- Notes outside the 88-key range (A0–C8) are moved by octaves into range.
- Converted data is saved in `plugins/Piano/cache/`.

!!! warning
    MIDI files with SMPTE timing are not supported.

## Limits

| Key | Values | Default | Description |
|---|---|---|---|
| `auto.midi-max-kb` | KB | 2048 | Larger files are not converted |
| `auto.midi-max-notes` | Note count | 30000 | Songs with more notes are not registered |
| `auto.volume-min` | 0–1 | 0.12 | Volume of the softest note |

A file that fails to convert is not registered and the console prints the reason on one line.
The plugin does not retry until the file changes.

| Failure reason |
|---|
| File too large |
| No playable notes |
| Too many notes |
| Error while reading the MIDI |

## /piano auto

| Command | Description |
|---|---|
| `/piano auto` | Song list |
| `/piano auto <song> [player]` | Plays a song |
| `/piano auto stop [player]` | Stops |

```text
/piano auto twinkle
```

The permission is `piano.auto`, and naming another player checks `piano.others`.

- Sound plays at the player's position and follows the player.
- The instrument and effect are the ones that player chose.
- Starting a new song replaces the one that is playing.
- With the piano screen closed the keys appear on the action bar, and with it open the pressed keys show on the screen.
- Playback stops when the player quits.
- MIDI velocity sets the volume.

## Melody and accompaniment

Conversion marks each note as melody or accompaniment, and the parts of an [NPC](npcs.en.md) use this split.

| Condition | Melody |
|---|---|
| Two or more tracks with enough difference in average pitch | The track with the highest average pitch |
| Otherwise | The highest note at each moment (only at or above the song's median pitch) |
