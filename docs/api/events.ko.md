# 이벤트

패키지는 `piano.api.event`입니다.
모두 Bukkit 이벤트입니다.
`@EventHandler`로 받습니다.
이벤트는 서버 메인 스레드에서 발생합니다.

## 목록

| 이벤트 | 시점 | 취소 가능 |
|---|---|---|
| `PianoNoteEvent` | 음이 나기 직전 | 예 |
| `PianoOpenEvent` | 피아노가 열리기 직전 | 예 |
| `PianoCloseEvent` | 피아노가 닫힌 뒤 | 아니오 |
| `PianoSongStartEvent` | 곡이 시작되기 직전 | 예 |
| `PianoSongStopEvent` | 곡이 끝나거나 멈춘 뒤 | 아니오 |
| `PianoStageChordEvent` | 무대의 화음 이펙트가 나오기 직전 | 예 |

취소 가능한 이벤트는 `Cancellable`을 구현합니다.
`isCancelled()`와 `setCancelled(boolean)`을 씁니다.

## PianoNoteEvent

건반으로 친 음, 곡이 낸 음, API로 보낸 음, NPC가 낸 음에 발생합니다.
취소하면 그 음은 소리가 나지 않습니다.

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

`PianoNoteEvent.Source` 열거형입니다.

| 값 | 설명 |
|---|---|
| `KEYBOARD` | 피아노 화면에서 친 음 |
| `SONG` | 플레이어를 따라가는 곡이 낸 음 |
| `API` | `PianoAPI.playNote(Player, ...)`로 낸 음 |
| `NPC` | 피아노 NPC가 낸 음, API 버전 2부터 |

### 발생하지 않는 경우

- `PianoAPI.playNote(Location, ...)`로 낸 음
- `PianoAPI.playSong(Location, ...)`으로 재생하는 곡의 음
- `PianoStage.playNote(...)`

## PianoOpenEvent

명령어, 피아노 아이템, 설치된 피아노, API로 여는 경우에 발생합니다.
취소하면 피아노가 열리지 않습니다.

| 메서드 | 반환 | 설명 |
|---|---|---|
| `getPlayer()` | `Player` | 피아노를 여는 플레이어 |

## PianoCloseEvent

피아노가 닫히고 소지품이 돌아온 뒤에 발생합니다.

| 메서드 | 반환 | 설명 |
|---|---|---|
| `getPlayer()` | `Player` | 피아노를 닫은 플레이어 |

## PianoSongStartEvent

플레이어에게 재생하는 곡, 고정 위치의 곡, NPC가 연주하는 곡에 발생합니다.
취소하면 곡이 시작되지 않습니다.

| 메서드 | 반환 | 설명 |
|---|---|---|
| `getPlayer()` | `Player` | 곡을 재생하는 플레이어<br>고정 위치의 곡이면 `null` |
| `getLocation()` | `Location` | 고정 위치, 복사본<br>플레이어를 따라가는 곡이면 `null` |
| `getSong()` | `String` | 곡 이름 |

NPC의 곡은 플레이어가 `null`입니다.
NPC의 곡은 위치가 NPC의 자리입니다.

## PianoSongStopEvent

곡이 끝까지 연주된 경우에 발생합니다.
곡을 멈춘 경우, 다른 곡으로 바뀐 경우, 플레이어가 나간 경우에도 발생합니다.

| 메서드 | 반환 | 설명 |
|---|---|---|
| `getPlayer()` | `Player` | 곡을 재생하던 플레이어<br>고정 위치의 곡이면 `null` |
| `getLocation()` | `Location` | 고정 위치, 복사본<br>플레이어를 따라가던 곡이면 `null` |
| `getSong()` | `String` | 곡 이름 |
| `isFinished()` | `boolean` | 끝까지 연주되었으면 `true`<br>중간에 끊겼으면 `false` |

## PianoStageChordEvent

API 버전 3부터 있습니다.
무대에 음이 화음 조건만큼 함께 들어오면 발생합니다.
취소하면 화음 이펙트가 나오지 않습니다.

| 메서드 | 반환 | 설명 |
|---|---|---|
| `getStage()` | `PianoStage` | 화음이 난 무대 |
| `getEffect()` | `String` | 나올 이펙트 이름<br>`sparkle`, `firework`, `beam`, `wave`, `flash` 중 하나 |
| `getMidi()` | `int` | 화음의 평균 MIDI 음 번호 |

- 무대의 `chord-effect`가 `random`이면 `getEffect()`는 고른 결과입니다.
- `chord-effect`가 `none`이면 이벤트가 발생하지 않습니다.
- `PianoStage.playNote(...)`로 보낸 음도 화음 조건에 들어갑니다.
- `/piano stage test`는 이 이벤트를 발생시키지 않습니다.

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
