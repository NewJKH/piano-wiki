# NPC 파일

경로는 `plugins/Piano/npcs/<이름>.yml`입니다.
NPC 하나당 파일 하나이고 파일 이름이 곧 NPC 이름입니다.
이름에는 한글, 영문, 숫자, 밑줄만 쓰고 길이는 1~16자입니다.
명령어나 `/piano admin` 화면에서 바꾼 값도 이 파일에 저장됩니다.

## 리로드

파일은 서버를 켤 때와 `/piano reload` 때 로드됩니다.
명령어나 `/piano admin` 화면에서 바꾼 값은 바로 적용됩니다.

| 상황 | 동작 |
|---|---|
| 파일 수정 | 다음 `/piano reload` 때 적용 |
| 새 파일 | 다음 `/piano reload` 때 NPC 생성 |
| 파일 삭제 | 다음 `/piano reload` 때 NPC 삭제 |
| 값이 잘못됨 | 그 항목만 이전 값 유지, 콘솔에 경고 출력 |
| YAML 파싱 실패 | 이전 설정 유지 |
| 새 파일에 위치 항목이 없음 | NPC를 만들지 않음, 콘솔에 경고 출력 |
| `song`이 곡 목록에 없음 | 콘솔에 경고 출력 |

콘솔에는 아래처럼 로그가 찍힙니다.

```text
NPC pianist: 파일 변경을 반영했습니다.
NPC pianist: 파일에서 새로 만들었습니다.
NPC pianist: 파일이 지워져 NPC를 삭제했습니다.
NPC pianist: volume 값 'x'이(가) 맞지 않아 '100'(으)로 둡니다.
```

## 위치

파일로 새 NPC를 만들 때는 `world`, `x`, `y`, `z`가 필수입니다.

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

`song`을 바꾸면 연주 중이던 곡은 멈춥니다.
`playing`이 `true`면 새 곡으로 다시 시작합니다.
`part-to`가 `part-from`보다 앞이면 곡 끝까지 연주합니다.
서버를 켤 때는 `loop`, `playing`이 둘 다 `true`인 NPC만 연주를 이어 갑니다.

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

겉모습 항목을 `default`로 두면 [config.yml](config-yml.ko.md)의 `npc.defaults`에 있는 같은 이름의 값이 적용됩니다.
`npc.defaults`를 바꾸면 `default`로 둔 NPC 전부에 같이 적용됩니다.
현재 기본값은 파일 안 주석에 적혀 있습니다.

| 항목 | `npc.defaults` 초기값 |
|---|---|
| `nametag` | true |
| `nametag-text` | '{name}' |
| `nametag-height` | 0.3 |
| `now-playing` | true |
| `scale` | 1.0 |
| `glow` | false |
| `glow-color` | white |
| `hand` | '' |

`effect`를 `default`로 두면 `play.default-effect` 값이 적용됩니다.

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

0.18.0 이전의 `npcs.yml`은 서버를 처음 켤 때 `npcs/<이름>.yml`로 자동 변환되고 원본은 `npcs.yml.bak`으로 남습니다.
`npcs/` 폴더가 이미 있으면 변환하지 않습니다.
