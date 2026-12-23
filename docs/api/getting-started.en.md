# API getting started

The API package is `piano.api`.
The event package is `piano.api.event`.
`PianoAPI.API_VERSION` is currently `4`.

## plugin.yml

| Key | Use when |
|---|---|
| `depend` | Piano must be present |
| `softdepend` | The plugin also works without Piano |

```yaml
depend: [Piano]
```

```yaml
softdepend: [Piano]
```

Both keys make Piano enable before your plugin.

## Build setup

There is no public Maven repository artifact.
Put `Piano-0.23.6.jar` in the `libs/` folder of the project.
Reference it as compile-only.
Do not include Piano classes in your plugin jar.

=== "Maven"

    ```xml
    <dependency>
      <groupId>piano</groupId>
      <artifactId>Piano</artifactId>
      <version>0.23.6</version>
      <scope>system</scope>
      <systemPath>${project.basedir}/libs/Piano-0.23.6.jar</systemPath>
    </dependency>
    ```

    A `system` scope dependency is not packaged into the output jar.

=== "Gradle"

    ```kotlin
    // build.gradle.kts
    dependencies {
        compileOnly(files("libs/Piano-0.23.6.jar"))
    }
    ```

    ```groovy
    // build.gradle
    dependencies {
        compileOnly files('libs/Piano-0.23.6.jar')
    }
    ```

## Getting the API

Piano registers `PianoAPI` as a Bukkit service when it enables.

```java
import org.bukkit.Bukkit;
import piano.api.PianoAPI;

PianoAPI piano = Bukkit.getServicesManager().load(PianoAPI.class);
if (piano == null) {
    // The Piano plugin is not enabled.
    return;
}
```

The static method `PianoAPI.get()` returns the same value.

```java
PianoAPI piano = PianoAPI.get();   // null when Piano is not enabled
```

- Handle `null` when using `softdepend`.
- Get the API in or after your plugin's `onEnable`.
- The service is unregistered when Piano disables.
- Get the reference again each time it is needed.

## Version check

`apiVersion()` returns the API version of the Piano installed on the server.
`PianoAPI.API_VERSION` is the value of the jar used at compile time.

```java
PianoAPI piano = Bukkit.getServicesManager().load(PianoAPI.class);
if (piano != null && piano.apiVersion() >= 4) {
    piano.npc("pianist").setLook("glow", "true");
}
```

| Version | Added |
|---|---|
| 1 | Instruments, songs, single notes, auto play, piano screen, events |
| 2 | `PianoNPC`, `npcs()`, `npc()`, `createNpc()`, `playTogether()`, `PianoNoteEvent.Source.NPC`, `PianoNoteEvent.getNpc()` |
| 3 | `PianoStage`, `stages()`, `stage()`, `stageAt()`, `createStage()`, `PianoStageChordEvent` |
| 4 | `PianoNPC.getLook()`, `PianoNPC.setLook()` |

## Compatibility

- Methods and events are only added.
- `API_VERSION` is raised when something is added.
- `API_VERSION` is never lowered.
- Check `apiVersion()` before using anything newer than version 1.
- Calling a method the installed Piano does not have throws an error.

## Threads

!!! warning
    Call every method on the server main thread only.
    This includes the methods of `PianoNPC` and `PianoStage`.

From an asynchronous task, switch to the main thread first.

```java
Bukkit.getScheduler().runTask(plugin, () -> {
    PianoAPI piano = Bukkit.getServicesManager().load(PianoAPI.class);
    if (piano != null) piano.playSong(player, "twinkle");
});
```

## Related pages

- [PianoAPI](piano-api.en.md)
- [PianoNPC](npc.en.md)
- [PianoStage](stage.en.md)
- [Events](events.en.md)
- [Examples](examples.en.md)
