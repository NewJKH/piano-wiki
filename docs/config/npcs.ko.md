# NPC 파일

경로는 `plugins/Piano/npcs/<이름>.yml`입니다.
파일 하나가 NPC 하나이고 파일 이름이 NPC 이름입니다.
이름은 한글, 영문, 숫자, 밑줄 1~16자입니다.
명령어와 `/piano admin` 화면의 변경도 이 파일에 저장됩니다.

## 반영

파일은 서버를 켤 때와 `/piano reload`를 실행할 때 읽습니다.
명령어와 `/piano admin` 화면의 변경은 바로 반영됩니다.

| 상황 | 동작 |
|---|---|
| 파일 수정 | 다음 `/piano reload`에 반영 |
| 새 파일 | 다음 `/piano reload`에 NPC 생성 |
| 파일 삭제 | 다음 `/piano reload`에 NPC 삭제 |
| 값이 맞지 않음 | 그 항목만 이전 값 유지, 콘솔 경고 |
| 파일이 YAML로 읽히지 않음 | 이전 설정 유지 |
| 새 파일에 위치 항목이 없음 | NPC를 만들지 않음, 콘솔 경고 |
| `song`이 곡 목록에 없음 | 콘솔 경고 |

콘솔 기록입니다.

```text
NPC pianist: 파일 변경을 반영했습니다.
NPC pianist: 파일에서 새로 만들었습니다.
NPC pianist: 파일이 지워져 NPC를 삭제했습니다.
NPC pianist: volume 값 'x'이(가) 맞지 않아 '100'(으)로 둡니다.
```

## 위치

`world`, `x`, `y`, `z`는 파일로 새 NPC를 만들 때 반드시 적습니다.

| 항목 | 값 | 설명 |
|---|---|---|
| `world` | 월드 이름 | 서 있는 월드 |
| `x`, `y`, `z` | 숫자 | 서 있는 자리 |
| `yaw` | 숫자 | 바라보는 방향. 0 남쪽, 90 서쪽, 180 북쪽, 270 동쪽 |

## 연주

| 항목 | 값 | 기본 | 설명 |
|---|---|---|---|
| `skin` | 플레이어 이름, 스킨 주소, 텍스처 값 | '' | 스킨. 비우면 기본 모습 |
| `song` | 곡 이름 | '' | 연주할 곡. 폴더 안의 곡은 `폴더/곡이름` |
| `part` | all, acc, melody, range | all | 파트. 전체, 반주, 메인, 구간 |
| `part-from` | 초 | 0.0 | `part`가 `range`일 때 구간의 시작 |
| `part-to` | 초 | 0.0 | 구간의 끝. 0은 곡 끝까지 |
| `instrument` | 악기 이름 | `play.default-sound` | 악기 |
| `effect` | default, 이펙트 이름 | default | 화음 이펙트. default는 `play.default-effect` |
| `range` | 1~256 | 32 | 소리가 들리는 거리(블록) |
| `volume` | 5~100 | 100 | 음량(%) |
| `loop` | true, false | false | 곡이 끝나면 처음부터 반복 |
| `sit` | true, false | false | 앉은 자세 |
| `playing` | true, false | false | 연주 상태. true는 시작, false는 정지 |

`song`을 바꾸면 연주 중이던 곡이 멈추고, `playing`이 `true`이면 새 곡으로 다시 시작합니다.
`part-to`가 `part-from`보다 앞이면 곡 끝까지 연주합니다.
서버가 켜질 때는 `loop`와 `playing`이 모두 `true`인 NPC만 이어서 연주합니다.

## 겉모습

| 항목 | 값 | 기본 | 설명 |
|---|---|---|---|
| `nametag` | default, true, false | default | 머리 위 이름표 |
| `nametag-text` | default, 글자 256자 이하 | default | 이름표 글자. `{name}`은 NPC 이름 |
| `nametag-height` | default, -1~3 | default | 이름표를 머리 위로 띄우는 높이(블록) |
| `now-playing` | default, true, false | default | 연주 중 이름표 아래의 "♪ 곡 제목" 줄 |
| `scale` | default, 0.25~4 | default | 몸 크기 배율 |
| `glow` | default, true, false | default | 몸의 발광 테두리 |
| `glow-color` | default, 색 이름 | default | 발광 색 |
| `hand` | default, 아이템 이름 | default | 손에 든 아이템. 비우면 빈손 |

## default

겉모습 항목의 `default`는 [config.yml](config-yml.ko.md)의 `npc.defaults`에 있는 같은 이름의 값을 따릅니다.
`npc.defaults`의 변경이 반영되면 `default`인 모든 NPC에 함께 적용됩니다.
파일 안의 주석에 지금의 기본값이 적힙니다.

| 항목 | `npc.defaults`의 처음 값 |
|---|---|
| `nametag` | true |
| `nametag-text` | '{name}' |
| `nametag-height` | 0.3 |
| `now-playing` | true |
| `scale` | 1.0 |
| `glow` | false |
| `glow-color` | white |
| `hand` | '' |

`effect`의 `default`는 `play.default-effect`를 따릅니다.

## 예

`plugins/Piano/npcs/pianist.yml`

```yaml
world: world
x: 110.5
y: 64.0
z: -8.4
yaw: 180.0

skin: ''
song: twinkle
part: all
part-from: 0.0
part-to: 0.0
instrument: grand
effect: default
range: 32
volume: 100
loop: false
sit: false

nametag: default
nametag-text: '&e{name}'
nametag-height: default
now-playing: default
scale: 1.2
glow: true
glow-color: gold
hand: default

playing: false
```

## 예전 파일

0.18.0 이전의 `npcs.yml`은 처음 켤 때 `npcs/<이름>.yml`로 옮겨지고 원본은 `npcs.yml.bak`으로 남습니다.
`npcs/` 폴더가 이미 있으면 옮기지 않습니다.
