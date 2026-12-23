# config.yml

경로는 `plugins/Piano/config.yml`입니다.
항목마다 서버 언어로 된 설명 주석이 달려 있습니다.

## 리로드

`config.yml`을 고친 뒤 `/piano reload`로 리로드합니다.
명령어나 `/piano admin` 설정 화면에서 바꾼 값은 바로 적용되고 `config.yml`에도 저장됩니다.

| 상황 | 동작 |
|---|---|
| 서버 시작 | 파일 로드 |
| 파일 수정 후 `/piano reload` | 적용 |
| 명령어, `/piano admin` 설정 화면에서 변경 | 즉시 적용, 파일에도 저장 |
| 값이 잘못됨 | 그 항목만 이전 값 유지, 콘솔에 경고 출력 |

값이 잘못되면 콘솔에 아래 경고가 찍힙니다.

```text
config.yml: <항목> 값 '…'이(가) 맞지 않아 '…'(으)로 둡니다.
```

아래 값은 잘못된 값으로 처리됩니다.

- true/false 항목에 true, false가 아닌 값
- 숫자 항목에 숫자가 아닌 값
- 숫자 항목에 음수 (`piano.model-yaw-offset`, `npc.seat-offset`, `npc.defaults.nametag-height` 제외)
- 없는 악기 이름, 이펙트 이름, 색 이름, 아이템 이름
- `permissions` 항목에 `everyone`, `op`, `none`이 아닌 값

## 구버전 콘피그 변환

0.19.0 이전의 `config.yml`은 섹션 구분 없이 모든 항목이 최상위에 있습니다.
서버를 처음 켤 때 한 번만 섹션 구조로 자동 변환되고 원본은 `config.yml.bak`으로 남습니다.
`config.yml.bak`이 이미 있으면 덮어쓰지 않습니다.
구버전의 `server-name` 항목은 삭제됩니다.

| 예전 이름 | 새 이름 |
|---|---|
| `give-item-on-join` | `general.give-item-on-join` |
| `default-sound` | `play.default-sound` |
| `default-effect` | `play.default-effect` |
| `effect-size` | `effect.size` |
| `effect-amount` | `effect.amount` |
| `effect-low` | `effect.low` |
| `effect-mid` | `effect.mid` |
| `effect-high` | `effect.high` |
| `effect-low-max` | `effect.low-max` |
| `effect-high-min` | `effect.high-min` |
| `effect-notes` | `effect.notes` |
| `effect-window-ms` | `effect.window-ms` |
| `auto-volume-min` | `auto.volume-min` |
| `midi-max-kb` | `auto.midi-max-kb` |
| `midi-max-notes` | `auto.midi-max-notes` |
| `max-placed-pianos` | `piano.max-placed` |
| `piano-lock-idle-seconds` | `piano.lock-idle-seconds` |
| `model-yaw-offset` | `piano.model-yaw-offset` |
| `anvils` | `piano.anvils` |
| `stage-default-max-pianos` | `stage.default-max-pianos` |
| `stage-max-bars` | `stage.max-bars` |
| `stage-max-ambient` | `stage.max-ambient` |
| `npc-seat-offset` | `npc.seat-offset` |
| `itemsadder-export` | `resource-pack.itemsadder-export` |
| `itemsadder-auto-zip` | `resource-pack.itemsadder-auto-zip` |
| `smp-link` | `smp.link` |
| `server-id` | `smp.server-id` |

## general

| 항목 | 값 | 기본 | 설명 |
|---|---|---|---|
| `general.give-item-on-join` | true, false | true | 접속할 때 피아노 아이템 지급 |
| `general.language` | auto, ko_kr, en_us, ja_jp, zh_cn | auto | 문구 언어. auto는 플레이어의 클라이언트 언어를 따름 |

언어가 정해지는 규칙은 [언어 파일](lang.ko.md) 문서에 있습니다.

## play

| 항목 | 값 | 기본 | 설명 |
|---|---|---|---|
| `play.default-sound` | grand, classic, felt, electric, harp, guitar, xylophone, musicbox, handpan, vibraphone, marimba, kalimba, pad | grand | 악기를 고른 적 없는 플레이어에게 적용되는 기본 악기 |
| `play.default-effect` | none, range, random, cherry, note, sparkle, snow, heart, firefly | range | 이펙트를 고른 적 없는 플레이어에게 적용되는 기본 이펙트. range는 음역별 이펙트 |

## effect

무대 밖에서 화음을 쳤을 때 나오는 이펙트 설정입니다.

| 항목 | 값 | 기본 | 설명 |
|---|---|---|---|
| `effect.notes` | 1~10 | 3 | 이펙트가 뜨는 데 필요한 음 개수 |
| `effect.window-ms` | 20~2000 | 200 | 이 시간(ms) 안에 음이 다 들어와야 이펙트가 뜸 |
| `effect.size` | 1~64 | 10.0 | 이펙트가 퍼지는 범위의 한 변 길이(블록) |
| `effect.amount` | 0~300 | 40 | 이펙트 한 번에 나오는 파티클 수 |
| `effect.low` | 이펙트 이름 | firefly | range일 때 낮은 화음에 쓰는 이펙트 |
| `effect.mid` | 이펙트 이름 | cherry | range일 때 중간 화음에 쓰는 이펙트 |
| `effect.high` | 이펙트 이름 | sparkle | range일 때 높은 화음에 쓰는 이펙트 |
| `effect.low-max` | 0~127 | 51 (D#3) | 화음 평균 MIDI 번호가 이 값 이하면 낮은음 |
| `effect.high-min` | 0~127 | 76 (E5) | 화음 평균 MIDI 번호가 이 값 이상이면 높은음 |

`effect.low`, `effect.mid`, `effect.high`에 `random`을 넣으면 그 음역은 화음마다 랜덤 이펙트가 나옵니다.

## auto

| 항목 | 값 | 기본 | 설명 |
|---|---|---|---|
| `auto.volume-min` | 0~1 | 0.12 | 자동 연주에서 가장 여린 음의 음량 |
| `auto.midi-max-kb` | KB | 2048 | 이보다 큰 MIDI 파일은 변환하지 않음 |
| `auto.midi-max-notes` | 음 개수 | 30000 | 음이 이보다 많은 곡은 등록하지 않음 |

## piano

| 항목 | 값 | 기본 | 설명 |
|---|---|---|---|
| `piano.max-placed` | 0 이상 | 0 | 서버 전체의 설치 피아노 수 제한. 0은 무제한 |
| `piano.lock-idle-seconds` | 초 | 180 | 설치된 피아노에서 건반 입력이 이 시간만큼 없으면 자리를 비움. 0은 끔 |
| `piano.model-yaw-offset` | 0, 90, 180, 270 | 0 | 설치한 피아노 모델의 방향 보정. 반대로 보이면 180 |
| `piano.sit` | true, false | true | 설치된 피아노를 우클릭하면 건반 앞에 앉음 |
| `piano.camera` | orbit, fixed, off | orbit | 설치된 피아노를 연주하는 동안의 카메라 시점. orbit은 피아노 주위를 회전, fixed는 한 자리에 고정, off는 본인 시점 |
| `piano.camera-radius` | 블록 | 7.0 | 카메라와 피아노 사이 거리. 블록에 막히면 줄어듦 |
| `piano.camera-height` | 블록 | 3.5 | 피아노 바닥 기준 카메라 높이 |
| `piano.camera-seconds` | 초 | 20 | 카메라가 피아노를 한 바퀴 도는 시간 |
| `piano.anvils` | 목록 | [] | 피아노로 지정한 모루 위치. `/piano set`, `/piano unset`으로 관리 |

## stage

| 항목 | 값 | 기본 | 설명 |
|---|---|---|---|
| `stage.default-max-pianos` | 0 이상 | 0 | 무대의 `max-pianos`가 `default`일 때 적용되는 무대당 피아노 수 제한. 0은 무제한 |
| `stage.max-bars` | 10~1000 | 150 | 무대 하나에 동시에 떠 있는 빛 막대 최대 개수 |
| `stage.max-ambient` | 100~5000 | 1200 | 무대 하나가 1초에 만드는 반짝임 최대 개수 |

무대별 옵션은 [무대 파일](stages.ko.md) 문서에 있습니다.

## npc

| 항목 | 값 | 기본 | 설명 |
|---|---|---|---|
| `npc.seat-offset` | -2~2 | 0.0 | 앉은 NPC의 높이 보정(블록) |
| `npc.defaults.nametag` | true, false | true | 머리 위 이름표 표시 |
| `npc.defaults.nametag-text` | 텍스트 | '{name}' | 이름표 텍스트. `{name}`은 NPC 이름으로 치환 |
| `npc.defaults.nametag-height` | -1~3 | 0.3 | 이름표를 머리 위로 띄우는 높이(블록) |
| `npc.defaults.now-playing` | true, false | true | 연주 중 이름표 아래에 "♪ 곡 제목" 줄 표시 |
| `npc.defaults.scale` | 0.25~4 | 1.0 | 몸 크기 배율 |
| `npc.defaults.glow` | true, false | false | 발광 테두리 |
| `npc.defaults.glow-color` | white, yellow, gold, red, light_purple, dark_purple, blue, aqua, green, dark_green, gray, black 등 | white | 발광 색 |
| `npc.defaults.hand` | 아이템 이름 | '' | 손에 든 아이템. 예: `stick`. 비우면 빈손 |

`npc.defaults`는 모든 NPC의 겉모습 기본값입니다.
NPC 파일에서 같은 이름의 항목이 `default`면 이 값이 적용됩니다.
`nametag-text`의 색은 `&a` 같은 & 코드나 `<gold>` 같은 MiniMessage 태그로 넣습니다.
줄바꿈은 `\n`입니다.
NPC별 항목은 [NPC 파일](npcs.ko.md) 문서에 있습니다.

## resource-pack

| 항목 | 값 | 기본 | 설명 |
|---|---|---|---|
| `resource-pack.mode` | auto, send, itemsadder, nexo, oraxen, off | auto | 리소스팩을 플레이어에게 보내는 방식 |
| `resource-pack.host` | true, false | true | `send`일 때 플러그인 내장 웹 서버로 리소스팩을 배포 |
| `resource-pack.port` | 포트 | 8163 | 내장 웹 서버 포트 |
| `resource-pack.public-address` | auto, 도메인, IP | auto | 플레이어가 리소스팩을 내려받는 주소 |
| `resource-pack.url` | 주소 | '' | 외부 리소스팩 주소, 적으면 내장 웹 서버를 켜지 않음 |
| `resource-pack.url-sha1` | SHA-1 | '' | 외부 리소스팩 파일의 SHA-1 |
| `resource-pack.required` | true, false | false | 리소스팩을 거부한 플레이어를 킥 |
| `resource-pack.itemsadder-export` | true, false | true | ItemsAdder가 있으면 리소스팩 내용을 ItemsAdder 폴더로 내보냄 |
| `resource-pack.itemsadder-auto-zip` | true, false | true | 내보낸 뒤 ItemsAdder의 `/iazip` 자동 실행 |

## permissions

권한(퍼미션)마다 기본으로 허용할 대상을 정합니다.

| 값 | 대상 |
|---|---|
| `everyone` | 모든 플레이어 |
| `op` | OP |
| `none` | 권한 플러그인에서 권한을 따로 받은 플레이어 |

| 항목 | 기본 | 권한 | 설명 |
|---|---|---|---|
| `permissions.use` | everyone | `piano.use` | 피아노 열기와 연주 |
| `permissions.sound` | everyone | `piano.sound` | 악기 바꾸기 |
| `permissions.effect` | everyone | `piano.effect` | 이펙트 바꾸기 |
| `permissions.sustain` | everyone | `piano.sustain` | 서스테인 켜고 끄기 |
| `permissions.auto` | everyone | `piano.auto` | 자동 연주 |
| `permissions.item` | everyone | `piano.item` | 피아노 아이템 받기 |
| `permissions.place` | op | `piano.place` | 피아노 설치와 회수 |
| `permissions.anvil` | op | `piano.anvil` | 모루를 피아노로 지정, 해제 |
| `permissions.npc` | op | `piano.npc` | NPC 관리 |
| `permissions.stage` | op | `piano.stage` | 무대 관리 |
| `permissions.reload` | op | `piano.reload` | 설정 리로드 |
| `permissions.others` | op | `piano.others` | 다른 플레이어 대상 명령어 사용 |
| `permissions.admin` | op | `piano.admin` | 관리 화면과 업데이트 알림 |
| `permissions.bypass` | none | `piano.bypass` | 다른 사람이 연주 중인 피아노 열기 |

바뀐 값은 접속 중인 플레이어에게도 바로 적용됩니다.
권한 플러그인에서 설정한 값이 이 기본값보다 우선합니다.
세부 규칙은 [권한](../permissions.ko.md) 문서에 있습니다.

## update

| 항목 | 값 | 기본 | 설명 |
|---|---|---|---|
| `update.check` | true, false | true | 6시간마다 새 버전 확인. 서버 정보는 전송하지 않음 |
| `update.notify-ops` | true, false | true | 새 버전이 있으면 OP와 `piano.admin` 권한이 있는 플레이어가 접속할 때 알림 |

자세한 동작은 [업데이트](../updates.ko.md) 문서에 있습니다.

## smp

| 항목 | 값 | 기본 | 설명 |
|---|---|---|---|
| `smp.link` | true, false | true | Star Music Player 연결 켜기, 끄기 |
| `smp.join-notice` | everyone, op, off | everyone | 접속할 때 채팅에 디스코드 안내를 띄울 대상. op는 OP와 `piano.admin` 권한이 있는 플레이어 |
| `smp.server-id` | 자동 생성 | | 자동 생성되는 식별자. 수정 금지 |

플레이어가 접속하면 채팅에 Star Music Player 디스코드 안내가 한 번 뜹니다.
안내는 접속한 본인에게만 보입니다.
안내를 끄려면 `smp.join-notice`를 `off`로 바꾸고 `/piano reload`로 리로드합니다.
OP와 `piano.admin` 권한이 있는 플레이어에게만 띄우려면 `op`로 바꿉니다.

400곡이 넘는 음악 MIDI는 Star Music Player 디스코드(<https://discord.gg/zmVwZ4tj48>)에서 받습니다.

## 전체 구조

```yaml
general:
  give-item-on-join: true
  language: auto
play:
  default-sound: grand
  default-effect: range
effect:
  notes: 3
  window-ms: 200
  size: 10.0
  amount: 40
  low: firefly
  mid: cherry
  high: sparkle
  low-max: 51
  high-min: 76
auto:
  volume-min: 0.12
  midi-max-kb: 2048
  midi-max-notes: 30000
piano:
  max-placed: 0
  lock-idle-seconds: 180
  model-yaw-offset: 0
  sit: true
  camera: orbit
  camera-radius: 7.0
  camera-height: 3.5
  camera-seconds: 20
  anvils: []
stage:
  default-max-pianos: 0
  max-bars: 150
  max-ambient: 1200
npc:
  seat-offset: 0.0
  defaults:
    nametag: true
    nametag-text: '{name}'
    nametag-height: 0.3
    now-playing: true
    scale: 1.0
    glow: false
    glow-color: white
    hand: ''
resource-pack:
  mode: auto
  host: true
  port: 8163
  public-address: auto
  url: ''
  url-sha1: ''
  required: false
  itemsadder-export: true
  itemsadder-auto-zip: true
permissions:
  use: everyone
  sound: everyone
  effect: everyone
  sustain: everyone
  auto: everyone
  item: everyone
  place: op
  anvil: op
  npc: op
  stage: op
  reload: op
  others: op
  admin: op
  bypass: none
update:
  check: true
  notify-ops: true
smp:
  link: true
  join-notice: everyone
```
