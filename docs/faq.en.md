# FAQ

## The resource pack is not applied. The keyboard is not shown.

The keyboard, the sounds and the piano model are all in the resource pack.
Check that `Piano-resourcepack-0.23.6.zip` is applied on the client.
The steps are in [Install](getting-started/install.en.md).

## The resource pack is not applied on a server with ItemsAdder.

With `resource-pack.itemsadder-auto-zip` at `false`, run `iazip` in the console yourself.
`/piano iaexport` exports the resource pack to the ItemsAdder folder again.

## There is no sound.

Check the "Jukebox/Note Blocks" slider in the Minecraft volume settings.
Piano sounds follow this slider.
The instrument sounds are in the resource pack.
Check that the pack is applied.

## The keyboard is cut off at the edge of the screen.

Lower GUI Scale in the Minecraft video settings.

## Pressing keys makes no sound.

The keys are read as English letters and digits.
With an input method for another script active, the key characters do not arrive.
Switch the keyboard to English input.

## The music cannot be heard outside a stage.

This is the intended behaviour.
Sounds and effects inside a stage reach only the people inside the stage.
Include the audience area in the stage area to let the audience hear it.

## An NPC cannot be heard.

An NPC outside a stage is heard only within `range` blocks.
The default is 32 blocks.

## It says "<name> is playing" and the piano does not open.

A standing piano is used by one person at a time.
The same applies while a playing NPC stands in front of that piano.
It is freed when the player closes the screen, moves more than 8 blocks away, or presses no key for `piano.lock-idle-seconds` seconds.

## How is the language changed?

Put a language code in `general.language` in `config.yml`.
`auto` shows each player their client language.
The texts are edited in the [language files](config/lang.en.md) of the `plugins/Piano/lang/` folder.

## It says "You do not have permission".

The message names the missing permission in brackets.
Change the default holder of that permission in the `permissions` section of `config.yml`.
A permission plugin can give it as well.
The list is in [Permissions](permissions.en.md).

## A change to permissions has no effect.

A permission given or taken in a permission plugin takes precedence over the `permissions` defaults.
A value other than `everyone`, `op`, `none` keeps the old value.
The console shows a warning.

## Commands cannot be used on another player.

Commands with another player in `[player]` check `piano.others`.
The default holder is OPs.
