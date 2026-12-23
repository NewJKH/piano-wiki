# Examples

Every example is a plugin with `depend: [Piano]` in `plugin.yml`, and the build setup is in [API getting started](getting-started.en.md). The commands of the examples are registered in `plugin.yml` as below.

```yaml
name: PianoExamples
version: 1.0
main: example.NoteExample
api-version: '1.21'
depend: [Piano]
commands:
  pianonote:
    description: Piano API example
```

## Play a note

`/pianonote` plays C, E and G at the player's position, 6 ticks apart.

```java
package example;

import org.bukkit.Bukkit;
import org.bukkit.command.Command;
import org.bukkit.command.CommandSender;
import org.bukkit.entity.Player;
import org.bukkit.plugin.java.JavaPlugin;
import piano.api.PianoAPI;

public final class NoteExample extends JavaPlugin {
  @Override
  public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
    if (!(sender instanceof Player player)) return true;
    PianoAPI piano = Bukkit.getServicesManager().load(PianoAPI.class);
    if (piano == null) return true;

    // Middle C (60), instrument felt, velocity 90, long ringing sample
    boolean played = piano.playNote(player, 60, "felt", 90, true);
    if (!played) sender.sendMessage("The note did not play.");

    // A null instrument uses the instrument the player has chosen.
    Bukkit.getScheduler().runTaskLater(this, () -> piano.playNote(player, 64, null, 90, true), 6L);
    Bukkit.getScheduler().runTaskLater(this, () -> piano.playNote(player, 67, null, 90, true), 12L);
    return true;
  }
}
```

## Play a song for a player

`/playsong` plays `twinkle` for that player, and running it again during playback stops the song.

```java
package example;

import org.bukkit.Bukkit;
import org.bukkit.command.Command;
import org.bukkit.command.CommandSender;
import org.bukkit.entity.Player;
import org.bukkit.plugin.java.JavaPlugin;
import piano.api.PianoAPI;

public final class SongExample extends JavaPlugin {
  private static final String SONG = "twinkle";

  @Override
  public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
    if (!(sender instanceof Player player)) return true;
    PianoAPI piano = Bukkit.getServicesManager().load(PianoAPI.class);
    if (piano == null) return true;

    if (SONG.equals(piano.songOf(player))) {
      piano.stopSong(player);                       // Stops the song when it is already playing.
      return true;
    }
    if (!piano.playSong(player, SONG)) {            // false when the song is missing or the start is cancelled
      sender.sendMessage("The song did not start. Songs: " + piano.songs());
      return true;
    }
    long seconds = piano.songLength(SONG) / 1000;
    sender.sendMessage(SONG + " playing (" + seconds + " s)");
    return true;
  }
}
```

## Create an NPC and make it play

`/makenpc` creates the NPC `pianist` at that spot, and it loops `twinkle` at the nearest free placed piano. An existing NPC of the same name is used instead, and `play()` returns `false` when no free piano is within the search radius.

```java
package example;

import org.bukkit.Bukkit;
import org.bukkit.command.Command;
import org.bukkit.command.CommandSender;
import org.bukkit.entity.Player;
import org.bukkit.plugin.java.JavaPlugin;
import piano.api.PianoAPI;
import piano.api.PianoNPC;

public final class NpcExample extends JavaPlugin {
  @Override
  public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
    if (!(sender instanceof Player player)) return true;
    PianoAPI piano = Bukkit.getServicesManager().load(PianoAPI.class);
    if (piano == null || piano.apiVersion() < 2) return true;

    PianoNPC npc = piano.npc("pianist");
    if (npc == null) npc = piano.createNpc("pianist", player.getLocation(), null);   // null skin = default look
    if (npc == null) {
      sender.sendMessage("The NPC was not created.");
      return true;
    }

    if (!npc.setSong("twinkle")) {
      sender.sendMessage("No such song.");
      return true;
    }
    npc.setPart(PianoNPC.Part.ALL);
    npc.setInstrument("felt");
    npc.setRange(48);                               // Heard up to 48 blocks away.
    npc.setVolume(0.8);
    npc.setLoop(true);

    if (!npc.isPlaying() && !npc.play()) sender.sendMessage("The NPC did not start.");
    return true;
  }
}
```

## Create a stage and set options

`/makestage` creates the stage `main` around the player and changes its options. The light bar position is moved to the player's position, and the effects are shown without sound.

```java
package example;

import org.bukkit.Bukkit;
import org.bukkit.Location;
import org.bukkit.command.Command;
import org.bukkit.command.CommandSender;
import org.bukkit.entity.Player;
import org.bukkit.plugin.java.JavaPlugin;
import piano.api.PianoAPI;
import piano.api.PianoStage;

public final class StageExample extends JavaPlugin {
  @Override
  public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
    if (!(sender instanceof Player player)) return true;
    PianoAPI piano = Bukkit.getServicesManager().load(PianoAPI.class);
    if (piano == null || piano.apiVersion() < 3) return true;

    // A box 21 by 21 blocks wide and 11 blocks high
    Location c1 = player.getLocation().add(-10, 0, -10);
    Location c2 = player.getLocation().add(10, 10, 10);
    PianoStage stage = piano.createStage("main", c1, c2);
    if (stage == null) {
      sender.sendMessage("The stage was not created.");
      return true;
    }

    stage.set("color", "part");
    stage.set("height", "8");
    stage.set("chord-effect", "firework");
    stage.set("intensity", "3");
    stage.set("ambient", "playing");
    if (!stage.set("chord-notes", "1")) {           // false outside 2 to 10
      sender.sendMessage("chord-notes: " + stage.get("chord-notes"));
    }

    // Moves the place the bars rise from to the player's position.
    stage.setAnchor(player.getLocation());

    // Shows the effects without sound.
    stage.playNote(60, 100, false);
    stage.playNote(64, 100, false);
    stage.playNote(67, 100, true);
    return true;
  }
}
```

## Intercept the stage chord event

Cancels the chord effect of the stage `main` and shows the effect name and MIDI number on the action bar of the players inside the stage.

```java
package example;

import net.kyori.adventure.text.Component;
import org.bukkit.Bukkit;
import org.bukkit.entity.Player;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.plugin.java.JavaPlugin;
import piano.api.PianoStage;
import piano.api.event.PianoStageChordEvent;

public final class ChordListener extends JavaPlugin implements Listener {
  @Override
  public void onEnable() {
    getServer().getPluginManager().registerEvents(this, this);
  }

  @EventHandler
  public void onChord(PianoStageChordEvent e) {
    PianoStage stage = e.getStage();
    if (!stage.name().equals("main")) return;

    e.setCancelled(true);                           // The stage does not show its chord effect.
    for (Player p : Bukkit.getOnlinePlayers()) {
      if (stage.contains(p.getLocation())) {
        p.sendActionBar(Component.text(e.getEffect() + " / MIDI " + e.getMidi()));
      }
    }
  }
}
```

## Change an NPC's look

`/npclook on` turns on the glow of the NPC `pianist` and changes its name tag, and `/npclook off` sets the values back to `npc.defaults`.

```java
package example;

import org.bukkit.Bukkit;
import org.bukkit.command.Command;
import org.bukkit.command.CommandSender;
import org.bukkit.plugin.java.JavaPlugin;
import piano.api.PianoAPI;
import piano.api.PianoNPC;

public final class NpcLookExample extends JavaPlugin {
  @Override
  public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
    PianoAPI piano = Bukkit.getServicesManager().load(PianoAPI.class);
    if (piano == null || piano.apiVersion() < 4) return true;
    PianoNPC npc = piano.npc("pianist");
    if (npc == null) return true;

    if (args.length > 0 && args[0].equals("off")) {
      npc.setLook("glow", "default");               // "default" follows npc.defaults of config.yml.
      npc.setLook("glow-color", "default");
      npc.setLook("nametag-text", "default");
      npc.setLook("hand", "default");
      return true;
    }

    npc.setLook("glow", "true");
    npc.setLook("glow-color", "gold");
    npc.setLook("nametag-text", "&6{name}");
    npc.setLook("hand", "");                        // empty hand
    if (!npc.setLook("scale", "9")) {               // false outside 0.25 to 4
      sender.sendMessage("scale: " + npc.getLook("scale"));
    }
    return true;
  }
}
```
