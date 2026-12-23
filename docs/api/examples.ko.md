# 예제

아래 예제는 전부 `plugin.yml`에 `depend: [Piano]`를 넣은 플러그인을 기준으로 하고, 빌드 설정은 [API 시작하기](getting-started.ko.md) 문서에 있습니다. 명령어가 나오는 예제는 아래처럼 `plugin.yml`에 그 명령어를 등록해야 동작합니다.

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

## 음 하나 내기

`/pianonote`를 입력하면 플레이어 위치에서 도, 미, 솔이 6틱 간격으로 차례로 나는 예제입니다.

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

    // 가운데 도(60), 악기 felt, 세기 90, 길게 울리는 음
    boolean played = piano.playNote(player, 60, "felt", 90, true);
    if (!played) sender.sendMessage("음을 내지 못했습니다.");

    // 악기가 null이면 플레이어가 고른 악기를 씁니다.
    Bukkit.getScheduler().runTaskLater(this, () -> piano.playNote(player, 64, null, 90, true), 6L);
    Bukkit.getScheduler().runTaskLater(this, () -> piano.playNote(player, 67, null, 90, true), 12L);
    return true;
  }
}
```

## 플레이어에게 곡 재생하기

`/playsong`을 입력하면 그 플레이어에게 `twinkle`이 재생되고, 재생 중에 다시 입력하면 멈추는 예제입니다.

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
      piano.stopSong(player);                       // 같은 곡이 재생 중이면 멈춥니다.
      return true;
    }
    if (!piano.playSong(player, SONG)) {            // 곡이 없거나 시작이 취소되면 false
      sender.sendMessage("곡을 시작하지 못했습니다. 곡 목록: " + piano.songs());
      return true;
    }
    long seconds = piano.songLength(SONG) / 1000;
    sender.sendMessage(SONG + " 재생 (" + seconds + "초)");
    return true;
  }
}
```

## NPC를 만들어 연주시키기

`/makenpc`를 입력하면 그 자리에 `pianist` NPC가 생기고 `twinkle`을 반복 연주하는 예제이며, 같은 이름의 NPC가 이미 있으면 새로 만들지 않고 그 NPC를 씁니다.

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
    if (npc == null) npc = piano.createNpc("pianist", player.getLocation(), null);   // 스킨 null = 기본 모습
    if (npc == null) {
      sender.sendMessage("NPC를 만들지 못했습니다.");
      return true;
    }

    if (!npc.setSong("twinkle")) {
      sender.sendMessage("그런 곡이 없습니다.");
      return true;
    }
    npc.setPart(PianoNPC.Part.ALL);
    npc.setInstrument("felt");
    npc.setRange(48);                               // 48블록까지 들립니다.
    npc.setVolume(0.8);
    npc.setLoop(true);

    if (!npc.isPlaying() && !npc.play()) sender.sendMessage("연주를 시작하지 못했습니다.");
    return true;
  }
}
```

## 무대를 만들고 옵션 바꾸기

`/makestage`를 입력하면 플레이어 주변에 `main` 무대를 만들어 옵션을 바꾸고, 빛 막대 위치를 플레이어 자리로 옮긴 뒤 소리 없이 이펙트만 보여 주는 예제입니다.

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

    // 가로세로 21블록, 높이 11블록의 상자
    Location c1 = player.getLocation().add(-10, 0, -10);
    Location c2 = player.getLocation().add(10, 10, 10);
    PianoStage stage = piano.createStage("main", c1, c2);
    if (stage == null) {
      sender.sendMessage("무대를 만들지 못했습니다.");
      return true;
    }

    stage.set("color", "part");
    stage.set("height", "8");
    stage.set("chord-effect", "firework");
    stage.set("intensity", "3");
    stage.set("ambient", "playing");
    if (!stage.set("chord-notes", "1")) {           // 2~10을 벗어나면 false
      sender.sendMessage("chord-notes: " + stage.get("chord-notes"));
    }

    // 빛 막대가 솟는 자리를 플레이어 위치로 옮깁니다.
    stage.setAnchor(player.getLocation());

    // 소리 없이 이펙트만 보여 줍니다.
    stage.playNote(60, 100, false);
    stage.playNote(64, 100, false);
    stage.playNote(67, 100, true);
    return true;
  }
}
```

## 무대 화음 이벤트 가로채기

`main` 무대에서 화음이 나면 무대의 화음 이펙트를 취소하고, 대신 무대 안 플레이어에게 이펙트 이름과 MIDI 번호를 액션바로 띄우는 예제입니다.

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

    e.setCancelled(true);                           // 무대의 화음 이펙트가 나오지 않습니다.
    for (Player p : Bukkit.getOnlinePlayers()) {
      if (stage.contains(p.getLocation())) {
        p.sendActionBar(Component.text(e.getEffect() + " / MIDI " + e.getMidi()));
      }
    }
  }
}
```

## NPC 겉모습 바꾸기

`/npclook on`을 입력하면 `pianist` NPC에 발광이 켜지고 이름표가 바뀌며, `/npclook off`를 입력하면 값이 `npc.defaults`로 돌아가는 예제입니다.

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
      npc.setLook("glow", "default");               // "default"는 config.yml의 npc.defaults를 따릅니다.
      npc.setLook("glow-color", "default");
      npc.setLook("nametag-text", "default");
      npc.setLook("hand", "default");
      return true;
    }

    npc.setLook("glow", "true");
    npc.setLook("glow-color", "gold");
    npc.setLook("nametag-text", "&6{name}");
    npc.setLook("hand", "");                        // 빈손
    if (!npc.setLook("scale", "9")) {               // 0.25~4를 벗어나면 false
      sender.sendMessage("scale: " + npc.getLook("scale"));
    }
    return true;
  }
}
```
