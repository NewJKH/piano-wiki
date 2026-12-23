# NPC 파일

NPC는 `plugins/Piano/npcs/<이름>.yml` 파일 하나에 하나씩 저장되고 파일 이름이 곧 NPC 이름입니다. 이름에는 한글, 영문, 숫자, 밑줄만 쓸 수 있고 길이는 1~16자입니다. 명령어나 `/piano admin` 화면에서 바꾼 값도 이 파일에 저장되기 때문에 어느 쪽으로 설정해도 결과는 같습니다.

## 리로드

파일을 고치거나 새로 넣거나 지운 뒤 `/piano reload`를 입력하면 그대로 반영되어, 새 파일은 NPC가 되고 지운 파일의 NPC는 삭제됩니다. 값이 잘못된 항목은 그 항목만 이전 값으로 남고 콘솔에 경고가 찍히며, `song`이 곡 목록에 없을 때도 경고가 찍힙니다. YAML 파싱에 실패한 파일은 이전 설정을 그대로 씁니다.

## 위치

파일로 새 NPC를 만들 때는 `world`, `x`, `y`, `z`가 필수이고, 빠져 있으면 NPC가 만들어지지 않고 콘솔에 경고가 찍힙니다.

| 항목 | 값 | 설명 |
|---|---|---|
| `world` | 월드 이름 | NPC가 있는 월드 |
| `x`, `y`, `z` | 숫자 | NPC 위치 |
| `yaw` | 숫자 | 바라보는 방향. 0 남쪽, 90 서쪽, 180 북쪽, 270 동쪽 |

## 연주

| 항목 | 값 | 기본 | 설명 |
|---|---|---|---|
| `skin` | 플레이어 이름, 스킨 주소, 텍스처 값 | '' | 스킨. 비우면 기본 스킨 |
| `song` | 곡 이름 | '' | 연주할 곡. 폴더 안의 곡은 `폴더/곡이름` |
| `part` | all, acc, melody, range | all | 파트. 순서대로 전체, 반주, 메인, 구간 |
| `part-from` | 초 | 0.0 | `part`가 `range`일 때 구간 시작 |
| `part-to` | 초 | 0.0 | 구간 끝. 0은 곡 끝까지 |
| `instrument` | 악기 이름 | `play.default-sound` | 악기 |
| `effect` | default, 이펙트 이름 | default | 화음 이펙트. default는 `play.default-effect` 값을 따름 |
| `range` | 1~256 | 32 | 소리가 들리는 거리(블록) |
| `volume` | 5~100 | 100 | 음량(%) |
| `loop` | true, false | false | 곡이 끝나면 처음부터 반복 |
| `sit` | true, false | false | 앉은 자세 |
| `playing` | true, false | false | 연주 상태. true는 시작, false는 정지 |

`song`을 바꾸면 연주 중이던 곡은 멈추고, `playing`이 `true`면 새 곡으로 다시 시작합니다. `part-to`가 `part-from`보다 앞이면 곡 끝까지 연주합니다. 서버를 재시작한 뒤에는 `loop`와 `playing`이 둘 다 `true`인 NPC만 연주를 이어 가므로, 상시 연주하는 NPC는 `loop`를 켜 둬야 합니다.

## 겉모습

| 항목 | 값 | 기본 | 설명 |
|---|---|---|---|
| `nametag` | default, true, false | default | 머리 위 이름표 |
| `nametag-text` | default, 텍스트 256자 이하 | default | 이름표 텍스트. `{name}`은 NPC 이름으로 치환 |
| `nametag-height` | default, -1~3 | default | 이름표를 머리 위로 띄우는 높이(블록) |
| `now-playing` | default, true, false | default | 연주 중 이름표 아래에 "♪ 곡 제목" 줄 표시 |
| `scale` | default, 0.25~4 | default | 몸 크기 배율 |
| `glow` | default, true, false | default | 발광 테두리 |
| `glow-color` | default, 색 이름 | default | 발광 색 |
| `hand` | default, 아이템 이름 | default | 손에 든 아이템. 비우면 빈손 |

## default

겉모습 항목을 `default`로 두면 [config.yml](config-yml.ko.md)의 `npc.defaults`에 있는 같은 이름의 값이 적용되고, `npc.defaults`를 바꾸면 `default`로 둔 NPC 전부가 함께 바뀝니다. 여러 NPC의 겉모습을 한꺼번에 맞추려면 NPC 파일은 `default`로 두고 `npc.defaults`만 고치면 됩니다. `effect`를 `default`로 두면 같은 방식으로 `play.default-effect` 값이 적용됩니다.

## 예제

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

## 구버전 파일

0.18.0 이전의 `npcs.yml`은 서버를 처음 켤 때 `npcs/<이름>.yml`로 자동 변환되고 원본은 `npcs.yml.bak`으로 남는데, `npcs/` 폴더가 이미 있으면 변환하지 않습니다.
