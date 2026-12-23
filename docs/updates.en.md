# Updates

## Update notice

When there is a new version, the console and the admins are notified. It does not download or install the new version.

## When it checks

The first check runs 10 seconds after server start, and it repeats every 6 hours. A failed check gives no notice and is retried at the next check.

## Who is told

When a new version is found, the running version, the new version and the release address are logged to the console once, and online OPs and players with `piano.admin` get a chat notice. OPs and players with `piano.admin` who join later get the same notice 4 seconds after joining. The join notice repeats on every join until the jar is replaced with the new version and the server is restarted.

The chat notice contains the running version and the new version, the first 4 lines of the release notes, a link to the download page and a link to the wiki.

## Settings

The two keys below are not on the `/piano admin` settings screen. They are edited in [config.yml](config/config-yml.en.md) and applied with `/piano reload`.

| Key | Values | Default | Description |
|---|---|---|---|
| `update.check` | true, false | true | Checks for a new version. With false no request is sent |
| `update.notify-ops` | true, false | true | Chat notice to OPs and players with `piano.admin`. With false only the console is logged |

## Information sent

The check is one GET request that reads the release information. The request contains no server information: no server identifier, address, port, player count or player names.

## How to update

1. Replace the old jar in the `plugins` folder with the new jar.
2. Restart the server.

Existing keys and values in `config.yml` are kept. Bundled language files get only new keys appended to the end of the file. Language files you added are not changed, and their missing keys are shown in the `en_us` text. How new keys are appended is in [Language files](config/lang.en.md).
