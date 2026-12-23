# FAQ

## The resource pack is not applied. The keyboard is not shown.

The keyboard, the sounds and the piano model are all in the resource pack, so check that `Piano-resourcepack-0.24.0.zip` is applied on the client.
The steps are in [Install](getting-started/install.en.md).

## The resource pack is not applied on a server with ItemsAdder.

With `resource-pack.itemsadder-auto-zip` at `false`, run `iazip` in the console yourself.
`/piano iaexport` exports the resource pack to the ItemsAdder folder again.

## There is no sound.

Piano sounds follow the "Jukebox/Note Blocks" slider in the Minecraft volume settings, so check that slider.
The instrument sounds are in the resource pack, so check that the pack is applied as well.

## The keyboard is cut off at the edge of the screen.

Lower GUI Scale in the Minecraft video settings.

## Pressing keys makes no sound.

The keys are read as English letters and digits, so the key characters do not arrive while an input method for another script is active.
Switch the keyboard to English input.

## The music cannot be heard outside a stage.

This is the intended behaviour, because sounds and effects inside a stage reach only the people inside the stage.
Include the audience area in the stage area to let the audience hear it.

## An NPC cannot be heard.

An NPC outside a stage is heard only within `range` blocks (default 32).

## It says "<name> is playing" and the piano does not open.

A standing piano is used by one person at a time and also stays closed while a playing NPC stands in front of it.
It is freed when the player closes the screen, moves more than 8 blocks away, or presses no key for `piano.lock-idle-seconds` seconds.

## How is the language changed?

Put a language code in `general.language` in `config.yml` and run `/piano reload`.
`auto` shows each player their client language.
Edit the texts in the [language files](config/lang.en.md) of the `plugins/Piano/lang/` folder and run `/piano reload`.

## It says "You do not have permission".

The message names the missing permission in brackets.
Change the default holder of that permission in the `permissions` section of `config.yml`, or give it with a permission plugin.
The list is in [Permissions](permissions.en.md).

## A change to permissions has no effect.

An edit to `config.yml` applies after `/piano reload` is run.
A permission given or taken in a permission plugin takes precedence over the `permissions` defaults.
A value other than `everyone`, `op`, `none` keeps the old value and the console shows a warning.

## Commands cannot be used on another player.

Commands with another player in `[player]` check `piano.others`, held by OPs by default.
