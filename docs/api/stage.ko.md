# PianoStage

`piano.api.PianoStage` 인터페이스입니다.
API 버전 3부터 있습니다.
`PianoAPI.stage(String)`, `PianoAPI.stageAt(Location)`, `PianoAPI.createStage(String, Location, Location)`으로 얻습니다.
무대는 월드 안의 상자 영역입니다.
바꾼 값은 바로 저장됩니다.
모든 메서드는 서버 메인 스레드에서 호출합니다.

## 메서드

| 메서드 | 반환 | 설명 |
|---|---|---|
| `name()` | `String` | 무대 이름 |
| `corner1()` | `Location` | 상자의 가장 낮은 모서리, 블록 좌표 |
| `corner2()` | `Location` | 상자의 가장 높은 모서리, 블록 좌표, 이 블록까지 포함 |
| `contains(Location location)` | `boolean` | 위치가 무대 안이면 `true` |
| `get(String option)` | `String` | 옵션 값<br>모르는 옵션이면 `null` |
| `set(String option, String value)` | `boolean` | 옵션을 바꿈<br>옵션이나 값이 맞지 않으면 `false` |
| `setAnchor(Location location)` | `void` | 빛 막대가 솟는 자리를 옮김<br>위치가 보는 방향 기준 왼쪽이 낮은 음 |
| `playNote(int midi, int velocity, boolean melody)` | `void` | 음 하나의 무대 이펙트를 보여 줌<br>소리 없음 |
| `remove()` | `void` | 무대를 지움 |

## 옵션

`get`과 `set`의 `option`에 쓰는 이름입니다.
값은 모두 문자열입니다.
옵션의 뜻과 기본값은 [무대](../stages.ko.md)에 있습니다.

| 옵션 | 값 | 설명 |
|---|---|---|
| `bars` | `on`, `off` | 빛 막대 |
| `color` | `rainbow`, `part`, `single` | 막대 색 방식 |
| `single` | 염료 색 이름, 예: `light_blue` | `color`가 `single`일 때의 색 |
| `height` | 1~32 | 막대 높이(블록) |
| `speed` | 1~40 | 막대 속도(블록/초) |
| `width` | 1~32 | 건반이 펼쳐지는 폭(블록) |
| `chord-notes` | 2~10 | 화음에 필요한 음 개수 |
| `chord-ms` | 20~2000 | 화음으로 묶는 시간(ms) |
| `chord-effect` | `none`, `random`, `sparkle`, `firework`, `beam`, `wave`, `flash` | 화음 이펙트 |
| `chord-sound` | `on`, `off` | 화음 소리 |
| `intensity` | 1~3 | 화음 이펙트 세기 |
| `who` | `players`, `npcs`, `both` | 반응할 연주자 |
| `range` | 8~256 | 빛 막대가 보이는 거리(블록) |
| `ambient` | `on`, `off`, `playing` | 상시 반짝임 |
| `ambient-density` | 1~5 | 반짝임 양 |
| `ambient-style` | `mixed`, `firefly`, `crit`, `glint` | 반짝임 종류 |
| `max-pianos` | 0~1000, `default` | 무대 안 피아노 수 한도, 0은 제한 없음 |

## 예

```java
PianoAPI piano = PianoAPI.get();
if (piano == null || piano.apiVersion() < 3) return;

Location c1 = player.getLocation().add(-10, 0, -10);
Location c2 = player.getLocation().add(10, 10, 10);
PianoStage stage = piano.createStage("main", c1, c2);
if (stage == null) return;

stage.set("color", "single");
stage.set("single", "light_blue");
stage.set("chord-effect", "firework");
stage.setAnchor(player.getLocation());
```
