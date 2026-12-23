# PianoAPI

`piano.api.PianoAPI`는 음, 곡, 피아노 화면, NPC, 무대를 다루는 메서드가 모여 있는 인터페이스입니다. 모든 메서드는 메인 스레드에서 호출해야 하며, 인스턴스를 가져오는 방법은 [API 시작하기](getting-started.ko.md) 문서에 있습니다.

## 값 규칙

| 항목 | 값 |
|---|---|
| 음 | MIDI 번호 21(A0)~108(C8), 60이 가운데 도 |
| 세기 | 1~127, 범위를 벗어나면 1~127로 보정 |
| 악기 id | `instruments()`가 반환하는 값, 예: `grand`, `felt`, `handpan` |
| 곡 이름 | `songs()`가 반환하는 값 |

## 음과 세션

| 메서드 | 반환 | 설명 |
|---|---|---|
| `playNote(Player player, int midi, String instrument, int velocity, boolean sustain)` | `boolean` | 플레이어 위치에서 음 하나를 재생<br>`PianoNoteEvent` 발생, 출처는 `API`<br>`instrument`가 `null`이면 플레이어가 쓰는 악기<br>`sustain`이 `true`면 길게 울리는 음<br>음이 범위를 벗어나거나 없는 악기면 `false`<br>리스너에서 이벤트를 취소하면 `false` |
| `playNote(Location location, int midi, String instrument, int velocity, boolean sustain)` | `boolean` | 지정한 위치에서 음 하나를 재생<br>이벤트는 발생하지 않음<br>`instrument`가 `null`이면 서버 기본 악기<br>음이 범위를 벗어나거나 없는 악기면 `false` |
| `instrumentOf(Player player)` | `String` | 플레이어가 선택한 악기<br>선택한 적이 없으면 서버 기본 악기 |
| `setInstrument(Player player, String instrument)` | `boolean` | 플레이어의 악기를 변경하고 저장<br>없는 id면 `false` |
| `session(Player player)` | `PianoSession` | 열려 있는 피아노의 현재 상태 스냅샷<br>피아노가 닫혀 있으면 `null` |

무대 안에서 난 음은 무대 안에 있는 플레이어에게만 들립니다.

### PianoSession

`session(Player)`이 돌려주는 불변 레코드이고, 호출한 시점의 상태를 담은 스냅샷이라서 최신 상태가 필요하면 다시 호출해야 합니다.

```java
public record PianoSession(String instrument, String effect, int octave, boolean sustain) {}
```

| 메서드 | 반환 | 설명 |
|---|---|---|
| `instrument()` | `String` | 사용 중인 악기 id |
| `effect()` | `String` | 사용 중인 파티클 이펙트 id, 꺼져 있으면 `none` |
| `octave()` | `int` | 건반의 옥타브 이동, -2~1 |
| `sustain()` | `boolean` | 서스테인이 켜져 있으면 `true` |

## 곡

| 메서드 | 반환 | 설명 |
|---|---|---|
| `playSong(Player player, String song)` | `boolean` | 플레이어에게 곡을 재생<br>소리는 플레이어의 악기로 플레이어를 따라다니며 재생<br>재생 중이던 곡은 새 곡으로 교체<br>없는 곡이면 `false`<br>리스너에서 `PianoSongStartEvent`를 취소하면 `false` |
| `stopSong(Player player)` | `boolean` | 플레이어의 곡을 정지<br>재생 중이 아니었으면 `false` |
| `songOf(Player player)` | `String` | 플레이어가 재생 중인 곡 이름<br>없으면 `null` |
| `playSong(Location location, String song, String instrument)` | `UUID` | 고정 위치에서 곡을 재생<br>`instrument`가 `null`이면 서버 기본 악기<br>`stopSong(UUID)`에 넘길 핸들을 반환<br>재생에 실패하면 `null` |
| `stopSong(UUID handle)` | `boolean` | `playSong(Location, String, String)`으로 재생한 곡을 정지<br>재생 중이 아니었으면 `false` |

고정 위치에서 재생하는 곡은 음이 나도 `PianoNoteEvent`가 발생하지 않고, 곡의 시작과 끝만 `PianoSongStartEvent`와 `PianoSongStopEvent`로 알 수 있습니다.

## 피아노

| 메서드 | 반환 | 설명 |
|---|---|---|
| `open(Player player)` | `boolean` | 플레이어에게 피아노를 열어 줌<br>이미 열려 있으면 `false`<br>리스너에서 `PianoOpenEvent`를 취소하면 `false` |
| `close(Player player)` | `boolean` | 플레이어의 피아노를 닫음<br>열려 있지 않았으면 `false` |
| `isOpen(Player player)` | `boolean` | 피아노가 열려 있으면 `true` |

## NPC

NPC 메서드는 API 버전 2부터 지원하고, 가져온 NPC 객체의 메서드는 [PianoNPC](npc.ko.md) 문서에 있습니다.

| 메서드 | 반환 | 설명 |
|---|---|---|
| `npcs()` | `List<PianoNPC>` | 피아노 NPC 전체 목록 |
| `npc(String name)` | `PianoNPC` | 이름으로 찾은 NPC<br>없으면 `null` |
| `createNpc(String name, Location location, String skin)` | `PianoNPC` | 지정한 위치에 NPC를 생성<br>NPC가 바라보는 방향은 `location`의 방향<br>`name`은 한글, 영문, 숫자, 밑줄 1~16자<br>`skin`은 스킨을 가져올 플레이어 이름, `null`이면 기본 스킨<br>이름이 중복되거나 값이 잘못되면 `null` |
| `playTogether(java.util.Collection<PianoNPC> npcs)` | `int` | 여러 NPC의 연주를 같은 틱에 시작<br>시작한 NPC 수를 반환 |

## 무대

무대 메서드는 API 버전 3부터 지원하고, 가져온 무대 객체의 메서드는 [PianoStage](stage.ko.md) 문서에 있습니다.

| 메서드 | 반환 | 설명 |
|---|---|---|
| `stages()` | `List<PianoStage>` | 무대 전체 목록 |
| `stage(String name)` | `PianoStage` | 이름으로 찾은 무대<br>없으면 `null` |
| `stageAt(Location location)` | `PianoStage` | 이 위치가 속한 무대<br>없으면 `null` |
| `createStage(String name, Location corner1, Location corner2)` | `PianoStage` | 같은 월드의 두 모서리를 잇는 영역에 무대를 생성<br>`name`은 영문, 숫자, 밑줄 1~16자<br>빛 막대는 무대 안에 있는 피아노 위에서 솟음<br>이름이 중복되거나 값이 잘못되면 `null` |

## 정보

| 메서드 | 반환 | 설명 |
|---|---|---|
| `static get()` | `PianoAPI` | API 인스턴스<br>Piano가 꺼져 있으면 `null` |
| `apiVersion()` | `int` | 서버에 설치된 Piano의 `API_VERSION` |
| `instruments()` | `List<String>` | 악기 id 목록, 피아노에서 악기를 넘기는 순서 그대로 |
| `instrumentName(String instrument)` | `String` | 악기의 표시 이름<br>없는 id면 `null` |
| `songs()` | `List<String>` | 재생 가능한 곡 이름 목록, 정렬된 상태 |
| `songLength(String song)` | `long` | 곡 길이(ms)<br>없는 곡이면 `-1` |

`int API_VERSION = 4` 상수는 컴파일할 때 쓴 jar의 API 버전이어서, 서버에 설치된 버전을 확인할 때는 `apiVersion()`을 씁니다.
