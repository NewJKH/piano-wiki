# 무대 파일

경로는 `plugins/Piano/stages/<이름>.yml`입니다.
파일 하나가 무대 하나이고 파일 이름이 무대 이름입니다.
이름은 영문, 숫자, 밑줄 1~16자입니다.
명령어와 `/piano admin` 화면의 변경도 이 파일에 저장됩니다.

## 반영

파일은 서버를 켤 때와 `/piano reload`를 실행할 때 읽습니다.
명령어와 `/piano admin` 화면의 변경은 바로 반영됩니다.

| 상황 | 동작 |
|---|---|
| 파일 수정 | 다음 `/piano reload`에 반영 |
| 새 파일 | 다음 `/piano reload`에 무대 생성 |
| 파일 삭제 | 다음 `/piano reload`에 무대 삭제 |
| 옵션 값이 맞지 않음 | 그 옵션만 이전 값 유지, 콘솔 경고 |
| 좌표가 정수가 아님 | 이전 범위 유지, 콘솔 경고 |
| 파일이 YAML로 읽히지 않음 | 이전 설정 유지 |
| 새 파일에 범위 항목이 없음 | 무대를 만들지 않음, 콘솔 경고 |

콘솔 기록입니다.

```text
무대 main: 파일 변경을 반영했습니다.
무대 main: 파일에서 새로 만들었습니다.
무대 main: 파일이 지워져 무대를 삭제했습니다.
무대 main: height 값 'x'이(가) 맞지 않아 '6'(으)로 둡니다.
```

## 범위

파일로 새 무대를 만들 때 반드시 적습니다.

| 항목 | 값 | 설명 |
|---|---|---|
| `world` | 월드 이름 | 무대가 있는 월드 |
| `x1`, `y1`, `z1` | 정수 | 첫 모서리의 블록 좌표 |
| `x2`, `y2`, `z2` | 정수 | 둘째 모서리의 블록 좌표 |

두 모서리의 블록은 범위에 포함됩니다.

## 빛 막대 자리

| 항목 | 값 | 설명 |
|---|---|---|
| `anchor.x`, `anchor.y`, `anchor.z` | 숫자 | 빛 막대가 솟는 자리. 건반 줄의 가운데 |
| `anchor.dx`, `anchor.dz` | 숫자 | 낮은 음에서 높은 음으로 가는 방향 |

`anchor` 묶음을 지우면 자리를 자동으로 다시 잡습니다.
자동 자리는 무대 안에 설치된 피아노 위이고, 피아노가 없으면 무대 바닥 가운데입니다.

## 옵션

| 항목 | 값 | 기본 | 설명 |
|---|---|---|---|
| `bars` | on, off | on | 음마다 솟는 빛 막대 |
| `color` | rainbow, part, single | rainbow | 막대 색 방식. rainbow는 음높이별, part는 멜로디와 반주, single은 한 가지 색 |
| `single` | 염료 색 이름 | light_blue | `color`가 `single`일 때의 색. 예: white, pink, yellow, lime |
| `height` | 1~32 | 6 | 막대가 솟는 높이(블록) |
| `speed` | 1~40 | 8 | 막대가 솟는 속도(블록/초) |
| `width` | 1~32 | 5 | 88건반이 펼쳐지는 폭(블록) |
| `chord-notes` | 2~10 | 3 | 화음 이펙트에 필요한 음 개수 |
| `chord-ms` | 20~2000 | 200 | 그 음들이 들어와야 하는 시간(ms) |
| `chord-effect` | none, random, sparkle, firework, beam, wave, flash | sparkle | 화음 이펙트 |
| `chord-sound` | on, off | off | 화음 이펙트에 차임 소리 추가 |
| `intensity` | 1~3 | 2 | 화음 이펙트 세기 |
| `who` | players, npcs, both | both | 무대 이펙트가 반응하는 연주자 |
| `range` | 8~256 | 64 | 빛 막대가 보이는 거리(블록) |
| `ambient` | on, off, playing | off | 상시 반짝임. on은 안에 사람이 있는 동안, playing은 연주 중 |
| `ambient-density` | 1~5 | 3 | 반짝임 양 |
| `ambient-style` | mixed, firefly, crit, glint | mixed | 반짝임 종류 |
| `max-pianos` | 0~1000, default | default | 무대 안의 피아노 한도. 0은 제한 없음. default는 `stage.default-max-pianos` |

`stage.default-max-pianos`는 [config.yml](config-yml.ko.md)의 항목입니다.
옵션의 동작은 [무대](../stages.ko.md)에 있습니다.

## 예

`plugins/Piano/stages/main.yml`

```yaml
world: world
x1: 100
y1: 64
z1: -20
x2: 120
y2: 76
z2: 0

anchor:
  x: 110.5
  y: 65.6
  z: -9.5
  dx: 1.0
  dz: 0.0

bars: on
color: rainbow
single: light_blue
height: 6
speed: 8
width: 5
chord-notes: 3
chord-ms: 200
chord-effect: sparkle
chord-sound: off
intensity: 2
who: both
range: 64
ambient: off
ambient-density: 3
ambient-style: mixed
max-pianos: default
```

## 예전 파일

0.18.0 이전의 `stages.yml`은 처음 켤 때 `stages/<이름>.yml`로 옮겨지고 원본은 `stages.yml.bak`으로 남습니다.
`stages/` 폴더가 이미 있으면 옮기지 않습니다.
