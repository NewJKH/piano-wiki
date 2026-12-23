# Auto play and MIDI

## songs folder

MIDI files (`.mid`, `.midi`) in the `plugins/Piano/songs` folder are added to the song list on `/piano reload`. A changed file is converted again, and a deleted file is removed from the list.

## Song names

The song name is the file name without the extension: `twinkle.mid` becomes `twinkle`. Spaces become `_`, so `my song.mid` becomes `my_song`. A file in a subfolder is prefixed with the folder name, so `songs/classic/twinkle.mid` becomes `classic/twinkle`. Of two songs with the same name, only one is registered.

## Conversion rules

All tracks are merged into one, the drum channel (10) is dropped, and notes outside the 88-key range (A0–C8) are moved by octaves into range. Notes played while the sustain pedal (CC64) is down and notes held for 0.6 seconds or more are long notes, and the rest are short notes.

!!! warning
    MIDI files with SMPTE timing are not supported.

## Limits

| Key | Values | Default | Description |
|---|---|---|---|
| `auto.midi-max-kb` | KB | 2048 | Larger files are not converted |
| `auto.midi-max-notes` | Note count | 30000 | Songs with more notes are not registered |
| `auto.volume-min` | 0–1 | 0.12 | Volume of the softest note |

A file that fails to convert is not registered, and the reason is logged to the console. It is not converted again until the file changes. The reasons are: file too large, no playable notes, too many notes, MIDI read error.

## /piano auto

| Command | Description |
|---|---|
| `/piano auto` | Song list |
| `/piano auto <song> [player]` | Plays a song |
| `/piano auto stop [player]` | Stops |

```text
/piano auto twinkle
```

`piano.auto` is required, and naming another player checks `piano.others` instead. The sound follows the player and uses that player's instrument and effect, and the volume follows the MIDI velocity. A new song replaces the one that is playing, and playback stops when the player leaves the server.

## Melody and accompaniment

Conversion marks each note as melody or accompaniment, and the parts of an [NPC](npcs.en.md) follow this split. With two or more tracks whose average pitches are 4 semitones or more apart, the track with the highest average is the melody. In other songs the highest note at each moment is the melody, and notes below the song's median pitch are accompaniment.
