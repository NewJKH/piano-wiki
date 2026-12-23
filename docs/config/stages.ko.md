# 무대 파일

무대는 `plugins/Piano/stages/<이름>.yml` 파일 하나에 하나씩 저장되고 파일 이름이 곧 무대 이름입니다. 이름에는 영문, 숫자, 밑줄만 쓸 수 있고 길이는 1~16자입니다. 명령어나 `/piano admin` 화면에서 바꾼 값도 이 파일에 저장되기 때문에 어느 쪽으로 설정해도 결과는 같습니다.

## 리로드

파일을 고치거나 새로 넣거나 지운 뒤 `/piano reload`를 입력하면 그대로 반영되어, 새 파일은 무대가 되고 지운 파일의 무대는 삭제됩니다. 옵션 값이 잘못되면 그 옵션만 이전 값으로 남고 좌표가 정수가 아니면 이전 범위가 유지되는데, 둘 다 콘솔에 경고가 찍힙니다. YAML 파싱에 실패한 파일은 이전 설정을 그대로 씁니다.

## 범위

파일로 새 무대를 만들 때는 아래 범위 항목이 필수이고, 빠져 있으면 무대가 만들어지지 않고 콘솔에 경고가 찍힙니다. 두 모서리 블록도 범위에 포함됩니다.

| 항목 | 값 | 설명 |
|---|---|---|
| `world` | 월드 이름 | 무대가 있는 월드 |
| `x1`, `y1`, `z1` | 정수 | 첫 번째 모서리의 블록 좌표 |
| `x2`, `y2`, `z2` | 정수 | 두 번째 모서리의 블록 좌표 |

## 빛 막대 위치

| 항목 | 값 | 설명 |
|---|---|---|
| `anchor.x`, `anchor.y`, `anchor.z` | 숫자 | 빛 막대가 솟는 위치. 건반 줄의 가운데 지점 |
| `anchor.dx`, `anchor.dz` | 숫자 | 낮은 음에서 높은 음으로 가는 방향 |

`anchor` 섹션을 지우면 위치가 자동으로 다시 잡히는데, 무대 안에 피아노가 설치돼 있으면 그 피아노 위가 되고 피아노가 없으면 무대 바닥 가운데가 됩니다.

## 옵션

| 항목 | 값 | 기본 | 설명 |
|---|---|---|---|
| `bars` | on, off | on | 음마다 솟는 빛 막대 |
| `color` | rainbow, part, single | rainbow | 막대 색 방식. rainbow는 음높이별, part는 멜로디와 반주 구분, single은 단색 |
| `single` | 염료 색 이름 | light_blue | `color`가 `single`일 때 쓰는 색. 예: white, pink, yellow, lime |
| `height` | 1~32 | 6 | 막대가 솟는 높이(블록) |
| `speed` | 1~40 | 8 | 막대가 솟는 속도(블록/초) |
| `width` | 1~32 | 5 | 88건반이 펼쳐지는 폭(블록) |
| `chord-notes` | 2~10 | 3 | 화음 이펙트에 필요한 음 개수 |
| `chord-ms` | 20~2000 | 200 | 이 시간(ms) 안에 음이 다 들어와야 화음 이펙트가 나옴 |
| `chord-effect` | none, random, sparkle, firework, beam, wave, flash | sparkle | 화음 이펙트 |
| `chord-sound` | on, off | off | 화음 이펙트에 차임 소리 추가 |
| `intensity` | 1~3 | 2 | 화음 이펙트 세기 |
| `who` | players, npcs, both | both | 무대 이펙트가 반응하는 연주자 |
| `range` | 8~256 | 64 | 빛 막대가 보이는 거리(블록) |
| `ambient` | on, off, playing | off | 상시 반짝임. on은 무대 안에 플레이어가 있는 동안, playing은 연주 중에만 |
| `ambient-density` | 1~5 | 3 | 반짝임 양 |
| `ambient-style` | mixed, firefly, crit, glint | mixed | 반짝임 종류 |
| `max-pianos` | 0~1000, default | default | 무대 안 피아노 수 제한. 0은 무제한. default는 `stage.default-max-pianos` 값을 따름 |

`max-pianos`가 `default`일 때 따르는 `stage.default-max-pianos`는 [config.yml](config-yml.ko.md)에 있는 항목이고, 옵션별 동작은 [무대](../stages.ko.md) 문서에 있습니다.

## 예제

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

## 구버전 파일

0.18.0 이전의 `stages.yml`은 서버를 처음 켤 때 `stages/<이름>.yml`로 자동 변환되고 원본은 `stages.yml.bak`으로 남는데, `stages/` 폴더가 이미 있으면 변환하지 않습니다.
