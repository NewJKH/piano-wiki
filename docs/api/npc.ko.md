# PianoNPC

`piano.api.PianoNPC` 인터페이스입니다.
API 버전 2부터 있습니다.
`PianoAPI.npc(String)` 또는 `PianoAPI.createNpc(String, Location, String)`으로 얻습니다.
바꾼 값은 바로 저장됩니다.
저장된 값은 재시작 뒤에도 남습니다.
모든 메서드는 서버 메인 스레드에서 호출합니다.

## 메서드

| 메서드 | 반환 | 설명 |
|---|---|---|
| `getName()` | `String` | NPC 이름 |
| `getLocation()` | `Location` | 서 있는 자리, 복사본 |
| `getSkin()` | `String` | 스킨을 가져온 플레이어 이름<br>기본 모습이면 `null` |
| `getSong()` | `String` | 연주할 곡<br>정해지지 않았으면 `null` |
| `setSong(String song)` | `boolean` | 곡을 정함<br>그런 곡이 없으면 `false`<br>연주 중이었으면 새 곡으로 다시 시작 |
| `getPart()` | `Part` | 맡은 파트 |
| `setPart(Part part)` | `void` | `ALL`, `ACCOMPANIMENT`, `MELODY` 중 하나로 정함<br>`RANGE`는 무시됨 |
| `setPartRange(long startMs, long endMs)` | `void` | 곡의 `startMs`부터 `endMs`까지의 음만 연주<br>`endMs`가 0 이하면 곡 끝까지<br>파트가 `RANGE`로 바뀜 |
| `getRangeStart()` | `long` | 구간 시작(ms) |
| `getRangeEnd()` | `long` | 구간 끝(ms)<br>0이면 곡 끝까지 |
| `getRange()` | `double` | 소리가 들리는 거리(블록) |
| `setRange(double blocks)` | `void` | 소리 거리, 1~256으로 맞춤 |
| `getVolume()` | `double` | 음량, 0.05~1.0 |
| `setVolume(double volume)` | `void` | 음량, 0.05~1.0으로 맞춤 |
| `getInstrument()` | `String` | 악기 id |
| `setInstrument(String instrument)` | `boolean` | 악기를 정함<br>모르는 id면 `false` |
| `getEffect()` | `String` | 입자 이펙트 id<br>꺼져 있으면 `none` |
| `setEffect(String effect)` | `boolean` | 이펙트를 정함<br>모르는 id면 `false` |
| `isLoop()` | `boolean` | 반복 여부 |
| `setLoop(boolean loop)` | `void` | 반복을 켜거나 끔 |
| `play()` | `boolean` | 맡은 파트의 처음부터 연주 시작<br>곡이 정해지지 않았으면 `false`<br>곡 파일이 없으면 `false`<br>리스너가 시작을 취소하면 `false` |
| `stop()` | `boolean` | 연주를 멈춤<br>연주 중이 아니었으면 `false` |
| `isPlaying()` | `boolean` | 연주 중이면 `true` |
| `remove()` | `void` | NPC를 완전히 지움 |
| `getLook(String option)` | `String` | 적용 중인 겉모습 값<br>NPC 자신의 값이 없으면 `config.yml`의 `npc.defaults` 값<br>모르는 옵션이면 `null`<br>API 버전 4부터 |
| `setLook(String option, String value)` | `boolean` | 겉모습 값을 정함<br>`"default"` 또는 `null`이면 `npc.defaults`를 따름<br>값이 맞지 않으면 `false`<br>API 버전 4부터 |

## Part

`PianoNPC.Part` 열거형입니다.

| 값 | 설명 |
|---|---|
| `ALL` | 모든 음 |
| `ACCOMPANIMENT` | 멜로디를 뺀 나머지 |
| `MELODY` | 멜로디만 |
| `RANGE` | 두 시각 사이의 모든 음, `setPartRange(long, long)`으로 정함 |

## 겉모습 옵션

`getLook`과 `setLook`의 `option`에 쓰는 이름입니다.
값은 모두 문자열입니다.

| 옵션 | 값 | 설명 |
|---|---|---|
| `nametag` | `true`, `false` | 머리 위 이름표 |
| `nametag-text` | 글자, 256자 이하 | 이름표 글자<br>`{name}`은 NPC 이름<br>색은 & 코드 또는 MiniMessage<br>줄 나눔은 `\n` |
| `nametag-height` | -1~3 | 이름표를 머리 위로 띄우는 높이(블록) |
| `now-playing` | `true`, `false` | 연주 중에 이름표 아래 곡 제목 줄 |
| `scale` | 0.25~4 | 몸 크기 배율 |
| `glow` | `true`, `false` | 발광 테두리 |
| `glow-color` | 색 이름, 예: `white`, `yellow`, `gold`, `red`, `aqua` | 발광 색 |
| `hand` | 아이템 이름, 빈 문자열은 빈손 | 손에 든 아이템 |

`setLook`은 NPC를 다시 만듭니다.

## 예

```java
PianoAPI piano = PianoAPI.get();
if (piano == null || piano.apiVersion() < 4) return;

PianoNPC npc = piano.createNpc("pianist", player.getLocation(), null);
if (npc == null) return;

npc.setSong("twinkle");
npc.setPart(PianoNPC.Part.ALL);
npc.setInstrument("felt");
npc.setRange(32);
npc.setLoop(true);
npc.setLook("glow", "true");
npc.play();
```
