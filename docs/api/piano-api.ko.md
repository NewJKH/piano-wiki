# PianoAPI

`piano.api.PianoAPI` 인터페이스입니다.
얻는 방법은 [API 시작하기](getting-started.ko.md)에 있습니다.
모든 메서드는 서버 메인 스레드에서 호출합니다.

## 값 규칙

| 항목 | 값 |
|---|---|
| 음 | MIDI 번호 21(A0)~108(C8), 60이 가운데 도 |
| 세기 | 1~127, 범위 밖의 값은 1~127로 맞춤 |
| 악기 id | `instruments()`가 돌려주는 값, 예: `grand`, `felt`, `handpan` |
| 곡 이름 | `songs()`가 돌려주는 값 |

## 음과 세션

| 메서드 | 반환 | 설명 |
|---|---|---|
| `playNote(Player player, int midi, String instrument, int velocity, boolean sustain)` | `boolean` | 플레이어 위치에서 음 하나를 냄<br>`PianoNoteEvent` 발생, 출처 `API`<br>`instrument`가 `null`이면 플레이어의 악기<br>`sustain`이 `true`면 길게 울리는 음<br>음이나 악기가 범위 밖이면 `false`<br>리스너가 이벤트를 취소하면 `false` |
| `playNote(Location location, int midi, String instrument, int velocity, boolean sustain)` | `boolean` | 위치에서 음 하나를 냄<br>이벤트 없음<br>`instrument`가 `null`이면 서버 기본 악기<br>음이나 악기가 범위 밖이면 `false` |
| `instrumentOf(Player player)` | `String` | 플레이어가 고른 악기<br>고른 적이 없으면 서버 기본값 |
| `setInstrument(Player player, String instrument)` | `boolean` | 플레이어의 악기를 바꾸고 저장<br>모르는 id면 `false` |
| `session(Player player)` | `PianoSession` | 열려 있는 피아노의 스냅샷<br>닫혀 있으면 `null` |

음이 나는 자리가 무대 안이면 무대 안에 있는 플레이어만 듣습니다.

### PianoSession

레코드입니다.
만든 뒤에는 값이 바뀌지 않습니다.

```java
public record PianoSession(String instrument, String effect, int octave, boolean sustain) {}
```

| 메서드 | 반환 | 설명 |
|---|---|---|
| `instrument()` | `String` | 쓰고 있는 악기 id |
| `effect()` | `String` | 쓰고 있는 입자 이펙트 id, 꺼져 있으면 `none` |
| `octave()` | `int` | 건반의 옥타브 이동, -2~1 |
| `sustain()` | `boolean` | 서스테인이 켜져 있으면 `true` |

## 곡

| 메서드 | 반환 | 설명 |
|---|---|---|
| `playSong(Player player, String song)` | `boolean` | 플레이어에게 곡을 재생<br>플레이어의 악기로 플레이어를 따라가며 소리가 남<br>재생 중이던 곡은 새 곡으로 바뀜<br>그런 곡이 없으면 `false`<br>리스너가 `PianoSongStartEvent`를 취소하면 `false` |
| `stopSong(Player player)` | `boolean` | 플레이어의 곡을 멈춤<br>재생 중이 아니었으면 `false` |
| `songOf(Player player)` | `String` | 플레이어가 재생 중인 곡 이름<br>없으면 `null` |
| `playSong(Location location, String song, String instrument)` | `UUID` | 고정된 위치에서 곡을 재생<br>`instrument`가 `null`이면 서버 기본 악기<br>`stopSong(UUID)`에 쓸 핸들을 돌려줌<br>시작하지 못하면 `null` |
| `stopSong(UUID handle)` | `boolean` | `playSong(Location, String, String)`으로 시작한 곡을 멈춤<br>재생 중이 아니었으면 `false` |

고정 위치에서 재생하는 곡의 음은 `PianoNoteEvent`를 발생시키지 않습니다.

## 피아노

| 메서드 | 반환 | 설명 |
|---|---|---|
| `open(Player player)` | `boolean` | 플레이어에게 피아노를 엶<br>이미 열려 있으면 `false`<br>리스너가 `PianoOpenEvent`를 취소하면 `false` |
| `close(Player player)` | `boolean` | 플레이어의 피아노를 닫음<br>열려 있지 않았으면 `false` |
| `isOpen(Player player)` | `boolean` | 피아노가 열려 있으면 `true` |

## NPC

API 버전 2부터 있습니다.
NPC 객체의 메서드는 [PianoNPC](npc.ko.md)에 있습니다.

| 메서드 | 반환 | 설명 |
|---|---|---|
| `npcs()` | `List<PianoNPC>` | 모든 피아노 NPC |
| `npc(String name)` | `PianoNPC` | 이 이름의 NPC<br>없으면 `null` |
| `createNpc(String name, Location location, String skin)` | `PianoNPC` | 위치에 NPC를 만듦<br>NPC는 위치가 보는 방향을 봄<br>`name`은 한글, 영문, 숫자, 밑줄 1~16자<br>`skin`은 스킨을 가져올 플레이어 이름, `null`이면 기본 모습<br>이름이 이미 쓰이거나 값이 맞지 않으면 `null` |
| `playTogether(java.util.Collection<PianoNPC> npcs)` | `int` | 여러 NPC를 같은 틱에 시작<br>시작한 NPC 수를 돌려줌 |

## 무대

API 버전 3부터 있습니다.
무대 객체의 메서드는 [PianoStage](stage.ko.md)에 있습니다.

| 메서드 | 반환 | 설명 |
|---|---|---|
| `stages()` | `List<PianoStage>` | 모든 무대 |
| `stage(String name)` | `PianoStage` | 이 이름의 무대<br>없으면 `null` |
| `stageAt(Location location)` | `PianoStage` | 위치를 포함하는 무대<br>없으면 `null` |
| `createStage(String name, Location corner1, Location corner2)` | `PianoStage` | 같은 월드의 두 모서리 사이에 무대를 만듦<br>`name`은 영문, 숫자, 밑줄 1~16자<br>무대 안의 피아노 위가 빛 막대가 솟는 자리가 됨<br>이름이 이미 쓰이거나 값이 맞지 않으면 `null` |

## 정보

| 메서드 | 반환 | 설명 |
|---|---|---|
| `static get()` | `PianoAPI` | API<br>Piano 플러그인이 켜져 있지 않으면 `null` |
| `apiVersion()` | `int` | 설치된 플러그인의 `API_VERSION` |
| `instruments()` | `List<String>` | 악기 id 목록, 피아노에서 악기를 넘기는 순서 |
| `instrumentName(String instrument)` | `String` | 악기의 표시 이름<br>모르는 id면 `null` |
| `songs()` | `List<String>` | 재생할 수 있는 곡 이름 목록, 정렬됨 |
| `songLength(String song)` | `long` | 곡 길이(ms)<br>그런 곡이 없으면 `-1` |

상수 `int API_VERSION = 4`는 컴파일에 쓴 jar의 API 버전입니다.
