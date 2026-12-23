# PianoNPC

`piano.api.PianoNPC`는 피아노 NPC 하나를 다루는 인터페이스이며, API 버전 2부터 지원합니다. `PianoAPI.npc(String)` 또는 `PianoAPI.createNpc(String, Location, String)`으로 가져옵니다. 바꾼 값은 바로 저장되며, 모든 메서드는 메인 스레드에서 호출해야 합니다.

## 메서드

| 메서드 | 반환 | 설명 |
|---|---|---|
| `getName()` | `String` | NPC 이름 |
| `getLocation()` | `Location` | NPC의 현재 위치, 복사본<br>피아노로 이동했으면 그 자리 |
| `getSkin()` | `String` | 스킨을 가져온 플레이어 이름<br>기본 스킨이면 `null` |
| `getSong()` | `String` | 연주할 곡<br>지정하지 않았으면 `null` |
| `setSong(String song)` | `boolean` | 곡을 지정<br>없는 곡이면 `false`<br>연주 중이었으면 새 곡으로 다시 시작 |
| `getPart()` | `Part` | 담당 파트 |
| `setPart(Part part)` | `void` | `ALL`, `ACCOMPANIMENT`, `MELODY` 중 하나로 지정<br>`RANGE`를 넣으면 무시 |
| `setPartRange(long startMs, long endMs)` | `void` | 곡의 `startMs`부터 `endMs`까지의 음만 연주<br>`endMs`가 0 이하면 곡 끝까지<br>파트가 `RANGE`로 바뀜 |
| `getRangeStart()` | `long` | 구간 시작(ms) |
| `getRangeEnd()` | `long` | 구간 끝(ms)<br>0이면 곡 끝까지 |
| `getRange()` | `double` | 소리가 들리는 거리(블록) |
| `setRange(double blocks)` | `void` | 소리가 들리는 거리, 1~256으로 보정 |
| `getVolume()` | `double` | 음량, 0.05~1.0 |
| `setVolume(double volume)` | `void` | 음량, 0.05~1.0으로 보정 |
| `getInstrument()` | `String` | 악기 id |
| `setInstrument(String instrument)` | `boolean` | 악기를 지정<br>없는 id면 `false` |
| `getEffect()` | `String` | 파티클 이펙트 id<br>꺼져 있으면 `none` |
| `setEffect(String effect)` | `boolean` | 이펙트를 지정<br>없는 id면 `false` |
| `isLoop()` | `boolean` | 반복 여부 |
| `setLoop(boolean loop)` | `void` | 반복을 켜거나 끔 |
| `getPiano()` | `Location` | NPC가 잡은 설치 피아노의 가운데<br>잡은 피아노가 없으면 고정된 피아노<br>둘 다 없으면 `null`<br>API 버전 5부터 |
| `setPiano(Location piano)` | `boolean` | 그 블록의 설치 피아노에 고정<br>`null`이면 고정 해제<br>설치 피아노가 없는 블록이면 `false`<br>API 버전 5부터 |
| `play()` | `boolean` | 탐색 반경 안의 빈 설치 피아노로 걸어가 앉은 뒤 담당 파트를 처음부터 연주<br>곡을 지정하지 않았으면 `false`<br>곡 파일이 없으면 `false`<br>반경 안에 빈 피아노가 없으면 `false` |
| `stop()` | `boolean` | 연주를 정지<br>연주 중이 아니었으면 `false` |
| `isPlaying()` | `boolean` | 연주 중이면 `true` |
| `remove()` | `void` | NPC를 완전히 삭제 |
| `getLook(String option)` | `String` | 현재 적용된 겉모습 값<br>NPC에 따로 지정한 값이 없으면 `config.yml`의 `npc.defaults` 값<br>없는 옵션이면 `null`<br>API 버전 4부터 |
| `setLook(String option, String value)` | `boolean` | 겉모습 값을 지정<br>`"default"` 또는 `null`이면 `npc.defaults`를 따름<br>값이 잘못되면 `false`<br>API 버전 4부터 |

## Part

`PianoNPC.Part`는 NPC가 맡는 파트를 나타내는 enum입니다. `RANGE`는 `setPartRange(long, long)`으로만 지정됩니다.

| 값 | 설명 |
|---|---|
| `ALL` | 전체 음 |
| `ACCOMPANIMENT` | 멜로디를 뺀 나머지 |
| `MELODY` | 멜로디만 |
| `RANGE` | 지정한 구간의 전체 음, `setPartRange(long, long)`으로 지정 |

## 겉모습 옵션

`getLook`, `setLook`의 `option`에 넣는 이름이며, 값은 전부 문자열입니다. `setLook`이 성공하면 NPC 엔티티가 다시 소환됩니다.

| 옵션 | 값 | 설명 |
|---|---|---|
| `nametag` | `true`, `false` | 머리 위 이름표 |
| `nametag-text` | 텍스트, 256자 이하 | 이름표 텍스트<br>`{name}`은 NPC 이름으로 치환<br>색은 & 코드나 MiniMessage<br>줄바꿈은 `\n` |
| `nametag-height` | -1~3 | 이름표를 머리 위로 띄우는 높이(블록) |
| `now-playing` | `true`, `false` | 연주 중 이름표 아래에 곡 제목 줄 표시 |
| `scale` | 0.25~4 | 몸 크기 배율 |
| `glow` | `true`, `false` | 발광 테두리 |
| `glow-color` | 색 이름, 예: `white`, `yellow`, `gold`, `red`, `aqua` | 발광 색 |
| `hand` | 아이템 이름, 빈 문자열은 빈손 | 손에 든 아이템 |

## 예제

```java
PianoAPI piano = PianoAPI.get();
if (piano == null || piano.apiVersion() < 5) return;

PianoNPC npc = piano.createNpc("pianist", player.getLocation(), null);
if (npc == null) return;

npc.setSong("twinkle");
npc.setPart(PianoNPC.Part.ALL);
npc.setInstrument("felt");
npc.setRange(32);
npc.setLoop(true);
npc.setLook("glow", "true");
if (!npc.play()) {
    // 탐색 반경 안에 빈 설치 피아노가 없습니다.
}
```
