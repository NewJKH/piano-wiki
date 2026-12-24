# API getting started

The Piano API lets other plugins work with notes, songs, NPCs and stages. The API is in the `piano.api` package and the events are in `piano.api.event`. `PianoAPI.API_VERSION` is currently `5`.

## plugin.yml

A plugin that requires Piano lists it under `depend` in `plugin.yml`, and a plugin that also works without it lists it under `softdepend`. Either way Piano loads first, and the API is available from `onEnable`.

```yaml
depend: [Piano]
```

```yaml
softdepend: [Piano]
```

## Build setup

Piano is not in a Maven repository. Put `Piano-0.26.12.jar` in the project's `libs/` folder and add it as a compile-only dependency. Piano classes are not included in the built jar.

=== "Maven"

    ```xml
    <dependency>
      <groupId>piano</groupId>
      <artifactId>Piano</artifactId>
      <version>0.26.12</version>
      <scope>system</scope>
      <systemPath>${project.basedir}/libs/Piano-0.26.12.jar</systemPath>
    </dependency>
    ```

=== "Gradle"

    ```kotlin
    // build.gradle.kts
    dependencies {
        compileOnly(files("libs/Piano-0.26.12.jar"))
    }
    ```

    ```groovy
    // build.gradle
    dependencies {
        compileOnly files('libs/Piano-0.26.12.jar')
    }
    ```

## Getting the API

`PianoAPI` is registered as a Bukkit service and is loaded from the services manager. It is `null` when Piano is not enabled.

```java
import org.bukkit.Bukkit;
import piano.api.PianoAPI;

PianoAPI piano = Bukkit.getServicesManager().load(PianoAPI.class);
if (piano == null) {
    // The Piano plugin is not enabled.
    return;
}
```

The static method `PianoAPI.get()` returns the same instance.

```java
PianoAPI piano = PianoAPI.get();   // null when Piano is not enabled
```

A `softdepend` plugin needs the `null` check. The service is unregistered when Piano is disabled, so the reference is loaded again each time it is used.

## Version check

When the Piano on the server is older than the jar used at compile time, calling a method it does not have throws an error. `apiVersion()` returns the API version of the Piano installed on the server, and features from version 2 on are called after checking this value, as below. Methods and events are only added, and `API_VERSION` is never lowered.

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
| 5 | `PianoNPC.getPiano()`, `PianoNPC.setPiano()` |

## Threads

!!! warning
    Every API method, including the methods of `PianoNPC` and `PianoStage`, must be called on the main thread only.

An asynchronous task hands the call over to the main thread, as below.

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
