# Language files

The path is `plugins/Piano/lang/<code>.yml`.
Every text of the plugin comes from these files, including chat, the action bar, the admin screen, item names, console lines and the comments in config files.

## Bundled languages

| Code | Language | Note |
|---|---|---|
| `ko_kr` | Korean | |
| `en_us` | English | |
| `ja_jp` | Japanese | Machine-translated |
| `zh_cn` | Simplified Chinese | Machine-translated |

On server start, only language files missing from the `lang` folder are written, and existing files are not overwritten.
The file name is the language code, and case is ignored.
The encoding is UTF-8.

## Choosing the language

Set `general.language` in [config.yml](config-yml.en.md).

| Value | Result |
|---|---|
| `auto` | Each player's client language |
| A language code | That language for every player and the console |

## Lookup order

Each text is looked up in this order, and the first one found is used.

1. The player's client language (with a language code in `general.language`, that language)
2. The nearest bundled language
3. `en_us`
4. `ko_kr`

The nearest bundled language is chosen by the first two letters of the language code.

| First two letters | Language read |
|---|---|
| `ko` | `ko_kr` |
| `ja` | `ja_jp` |
| `zh` | `zh_cn` |
| Other | `en_us` |

At each step the file in the `lang` folder is read first, and the text bundled in the plugin is read if the file lacks it.

## Server language

Console lines, replies to console commands and file comments use the server language.

| `general.language` | Server language |
|---|---|
| A language code | That language |
| `auto` | `ko_kr` when the server's Java default language is Korean, otherwise `en_us` |

## Format

```yaml
piano.err.no-song: '<err>No such song.'
piano.auto.started: '<ok>Auto play: {0} ({1} notes)'
piano.model.lore:
  - '<gray>Right-click a block to place'
  - '<gray>Sneak and punch to pick up'
```

| Item | Content |
|---|---|
| Key | A dotted name. Do not change it |
| Value | [MiniMessage](https://docs.advntr.dev/minimessage/format.html) format. Examples: `<gold>`, `<bold>` |
| `{0}`, `{1}` | Places the plugin fills in. The order may change. A removed place drops that value |
| Several lines | A list (`- '…'`) or `\n` inside the string |
| The character `<` | A `<` that is not a tag is written `\<`. Example: `'<use>/piano sound \<name>'` |

Tags inside a value that fills `{0}` are not parsed.
Screen titles, console lines and file comments show the text without tags.

## Shorthand tags

Each is replaced by the MiniMessage below before parsing.

| Shorthand tag | Replaced by | Use |
|---|---|---|
| `<ok>` | `<green>✔ ` | Success |
| `<err>` | `<red>✖ ` | Failure |
| `<hint>` | `<dark_gray>  › <gray>` | Grey note line |
| `<head>` | `<dark_gray>━━ <gold><bold>` | Start of a title |
| `</head>` | `</bold><dark_gray> ━━` | End of a title |
| `<li>` | `<dark_gray> • <yellow>` | List line |
| `<k>` | `<gray>` | Name of a value |
| `<v>` | `<white>` | Value |
| `<cmd>` | `<aqua>` | Command |
| `<use>` | `<dark_gray> ▸ <aqua>` | Usage line |

Wrap a title as `<head>Title</head>`.

## Applying changes

Language files are read when the server starts and when `/piano reload` is run.
Edited files, new files and deleted files are all applied by `/piano reload`.
The console shows this line after a reload.

```text
Language files reloaded.
```

## Missing keys

| Situation | Result |
|---|---|
| Key missing from the file | Text bundled in the plugin |
| Key missing everywhere | The key name is shown. `lang: missing key <key>` once in the console |
| File is not readable as YAML | Warning `lang/<file>: …` in the console. That language uses the bundled texts |

## New keys after an update

On server start the files of the four bundled languages are checked.
Keys missing from a file are appended to its end under the comment `# added by Piano <version>`.
Existing keys and edited values are left as they are.
Nothing is appended to language files you added yourself.

## Adding a language

1. Copy `plugins/Piano/lang/en_us.yml`.
2. Save it under the new code, such as `fr_fr.yml`.
3. Translate the values.
4. Save, then run `/piano reload`.

Keep the key names, the `{0}` places and the tags.
The code is the Minecraft client language code in lower case.
With `auto`, the file is used for players whose client language equals that code.
The nearest-language rule does not apply to added languages, so with only `fr_fr.yml` a player whose client is `fr_ca` sees `en_us`.
Untranslated keys may be deleted, and a missing key is shown in `en_us`.
To use the language for every player, put its code in `general.language`.
