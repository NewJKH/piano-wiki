# 이벤트

이벤트는 `piano.api.event` 패키지의 Bukkit 이벤트이며, `@EventHandler` 리스너로 받습니다. 모두 메인 스레드에서 발생합니다.

## 목록

| 이벤트 | 시점 | 취소 가능 |
|---|---|---|
| `PianoNoteEvent` | 음이 나기 직전 | 가능 |
| `PianoOpenEvent` | 피아노가 열리기 직전 | 가능 |
| `PianoCloseEvent` | 피아노가 닫힌 뒤 | 불가 |
| `PianoSongStartEvent` | 곡이 시작되기 직전 | 가능 |
| `PianoSongStopEvent` | 곡이 끝나거나 멈춘 뒤 | 불가 |
| `PianoStageChordEvent` | 무대의 화음 이펙트가 나오기 직전 | 가능 |

취소 가능한 이벤트는 `Cancellable`을 구현하며, `isCancelled()`, `setCancelled(boolean)`을 씁니다.

## PianoNoteEvent

건반으로 친 음, 곡 재생으로 난 음, API로 낸 음, NPC가 낸 음마다 소리가 나기 직전에 발생합니다. 취소하면 그 음은 나지 않습니다.

| 메서드 | 반환 | 설명 |
|---|---|---|
| `getPlayer()` | `Player` | 음을 낸 플레이어<br>출처가 `NPC`면 `null` |
| `getMidi()` | `int` | MIDI 음 번호, 21(A0)~108(C8) |
| `getInstrument()` | `String` | 악기 id, 예: `grand` |
| `getVelocity()` | `int` | 세기, 1~127<br>건반으로 친 음은 항상 127 |
| `isSustain()` | `boolean` | 길게 울리는 음이면 `true` |
| `getSource()` | `Source` | 음의 출처 |
| `getNpc()` | `String` | 음을 낸 NPC의 이름<br>플레이어가 낸 음이면 `null`<br>API 버전 2부터 |

### Source

`PianoNoteEvent.Source`는 음의 출처를 나타내는 enum이며, `getSource()`가 반환합니다.

| 값 | 설명 |
|---|---|
| `KEYBOARD` | 피아노 화면에서 친 음 |
| `SONG` | 플레이어를 따라다니는 곡에서 난 음 |
| `API` | `PianoAPI.playNote(Player, ...)`로 낸 음 |
| `NPC` | 피아노 NPC가 낸 음, API 버전 2부터 |

### 발생하지 않는 경우

플레이어도 NPC도 없는 음에는 발생하지 않습니다. `PianoAPI.playNote(Location, ...)`로 낸 음, `PianoAPI.playSong(Location, ...)`으로 재생하는 곡의 음, `PianoStage.playNote(...)`가 이에 속합니다.

## PianoOpenEvent

명령어, 피아노 아이템, 설치된 피아노, 지정한 모루, API 어느 쪽으로 열어도 발생합니다. 취소하면 피아노가 열리지 않습니다.

| 메서드 | 반환 | 설명 |
|---|---|---|
| `getPlayer()` | `Player` | 피아노를 여는 플레이어 |

## PianoCloseEvent

피아노가 닫히고 인벤토리가 복구된 뒤에 발생합니다.

| 메서드 | 반환 | 설명 |
|---|---|---|
| `getPlayer()` | `Player` | 피아노를 닫은 플레이어 |

## PianoSongStartEvent

플레이어에게 재생하는 곡, 고정 위치에서 재생하는 곡, NPC가 연주하는 곡 모두 시작 직전에 발생합니다. 취소하면 곡이 시작되지 않습니다. NPC의 곡은 NPC가 피아노에 앉은 뒤 발생하며, `getPlayer()`가 `null`이고 `getLocation()`이 NPC 위치입니다. 취소하면 NPC는 피아노를 놓습니다.

| 메서드 | 반환 | 설명 |
|---|---|---|
| `getPlayer()` | `Player` | 곡을 재생하는 플레이어<br>고정 위치의 곡이면 `null` |
| `getLocation()` | `Location` | 고정 위치, 복사본<br>플레이어를 따라가는 곡이면 `null` |
| `getSong()` | `String` | 곡 이름 |

## PianoSongStopEvent

곡이 끝까지 연주됐을 때, 멈췄을 때, 다른 곡으로 바뀌었을 때, 플레이어가 나갔을 때 발생합니다. 끝까지 연주됐으면 `isFinished()`가 `true`입니다.

| 메서드 | 반환 | 설명 |
|---|---|---|
| `getPlayer()` | `Player` | 곡을 재생하던 플레이어<br>고정 위치의 곡이면 `null` |
| `getLocation()` | `Location` | 고정 위치, 복사본<br>플레이어를 따라가던 곡이면 `null` |
| `getSong()` | `String` | 곡 이름 |
| `isFinished()` | `boolean` | 끝까지 연주되었으면 `true`<br>중간에 끊겼으면 `false` |

## PianoStageChordEvent

API 버전 3부터 지원합니다. 무대에서 화음 조건이 채워지면 발생하며, 취소하면 화음 이펙트가 나오지 않습니다.

| 메서드 | 반환 | 설명 |
|---|---|---|
| `getStage()` | `PianoStage` | 화음이 난 무대 |
| `getEffect()` | `String` | 재생될 이펙트 이름<br>`sparkle`, `firework`, `beam`, `wave`, `flash` 중 하나 |
| `getMidi()` | `int` | 화음의 평균 MIDI 음 번호 |

`chord-effect`가 `random`이면 `getEffect()`는 뽑힌 이펙트를 반환하며, `none`이면 이벤트가 발생하지 않습니다. `PianoStage.playNote(...)`로 낸 음도 화음 판정에 포함되고, `/piano stage test`로는 발생하지 않습니다.

## 리스너 등록

```java
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.plugin.java.JavaPlugin;
import piano.api.event.PianoNoteEvent;

public final class MyPlugin extends JavaPlugin implements Listener {
  @Override
  public void onEnable() {
    getServer().getPluginManager().registerEvents(this, this);
  }

  @EventHandler
  public void onNote(PianoNoteEvent e) {
    if (e.getMidi() > 96) e.setCancelled(true);
  }
}
```
