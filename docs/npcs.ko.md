# NPC

사람 모양 NPC가 곡을 연주합니다.
바닐라 마네킹 엔티티를 쓰므로 다른 플러그인은 필요 없습니다.

| 항목 | 값 |
|---|---|
| 권한 | `piano.npc` (기본 OP) |
| 저장 | `plugins/Piano/npcs/<이름>.yml` |
| 이름 | 한글, 영문, 숫자, 밑줄 1~16자 |

## 만들기

```text
/piano npc create <이름> [스킨]
```

```text
/piano npc create pianist
```

- NPC는 내 위치에 내가 보는 방향을 향해 생깁니다.
- 설치된 피아노(6블록 안)를 바라보고 만들면 그 피아노 앞에 건반 쪽을 보고 섭니다.
- 스킨을 생략하거나 `-`로 적으면 기본 모습으로 생깁니다.

콘솔에서는 위치를 적습니다.

```text
/piano npc create <이름> <스킨|-> <월드> <x> <y> <z> [방향]
```

방향은 yaw 값입니다.
생략하면 0입니다.

| yaw | 방향 |
|---|---|
| 0 | 남쪽 |
| 90 | 서쪽 |
| 180 | 북쪽 |
| 270 | 동쪽 |

## 스킨 형식

| 형식 | 값 |
|---|---|
| 플레이어 이름 | 영문, 숫자, 밑줄 1~16자 |
| 스킨 파일 주소 | `http://textures.minecraft.net/texture/...` |
| 텍스처 값 | base64 문자열 |

만든 뒤에는 `/piano admin`의 NPC 화면이나 NPC 파일의 `skin`에서 스킨을 바꿉니다.

## 곡, 파트, 구간

| 명령어 | 설명 |
|---|---|
| `/piano npc song <이름> <곡>` | 연주할 곡 |
| `/piano npc part <이름> 전체` | 모든 음 (기본) |
| `/piano npc part <이름> 반주` | 메인을 뺀 나머지 |
| `/piano npc part <이름> 메인` | 메인만 |
| `/piano npc part <이름> 부분 <시작> [끝]` | 곡의 한 구간 |

```text
/piano npc song pianist twinkle
/piano npc part pianist 부분 0:30 1:15
```

- 연주 중에 곡을 바꾸면 새 곡으로 다시 시작합니다.
- 구간의 시작과 끝은 초 또는 분:초로 적습니다.
- 끝은 시작보다 뒤여야 합니다.
- 끝을 생략하면 곡 끝까지 연주합니다.
- 연주 중에 바꾼 구간은 다음 연주부터 적용됩니다.
- 파트 이름은 `all`, `acc`, `melody`, `range`로 적어도 됩니다.

메인과 반주의 기준은 [자동 연주·MIDI](auto-play.ko.md)에 있습니다.

## 재생, 정지, 반복

| 명령어 | 설명 |
|---|---|
| `/piano npc play <이름...>` | 연주 시작, 여럿이면 같은 순간에 시작 |
| `/piano npc play all` | 모든 NPC를 동시에 시작 |
| `/piano npc stop <이름...>` | 정지 |
| `/piano npc stop all` | 모든 NPC 정지 |
| `/piano npc loop <이름> [on\|off]` | 반복 연주, 값을 생략하면 전환 |

- 곡이 끝나면 2초 뒤에 멈춥니다.
- 반복이 켜져 있으면 처음부터 다시 연주합니다.
- 반복 중이던 NPC는 서버 재시작 뒤에도 이어서 연주합니다.

두 NPC가 파트를 나눠 연주하는 예입니다.

```text
/piano npc create left
/piano npc create right
/piano npc song left twinkle
/piano npc song right twinkle
/piano npc part left 반주
/piano npc part right 메인
/piano npc play left right
```

## 그 밖의 명령어

| 명령어 | 설명 |
|---|---|
| `/piano npc range <이름> <블록>` | 소리가 들리는 거리 (1~256) |
| `/piano npc volume <이름> <5~100>` | 음량 (%) |
| `/piano npc instrument <이름> <악기>` | 악기 |
| `/piano npc effect <이름> <이펙트>` | 화음 이펙트 |
| `/piano npc move <이름>` | 내 위치로 이동 |
| `/piano npc sit <이름>` | 앉기와 서기 전환 |
| `/piano npc remove <이름>` | 삭제 |
| `/piano npc list` | 목록 |

- 무대 밖에서는 `range` 블록 안에 있는 사람에게만 들립니다.
- 소리는 가장자리로 갈수록 작아집니다.
- [무대](stages.ko.md) 안의 NPC 소리는 `range`와 관계없이 무대 전체에 들립니다.
- 무대 안에서는 NPC의 이펙트 대신 무대의 이펙트가 나옵니다.
- 악기와 이펙트 이름은 [연주](playing.ko.md)와 같습니다.
- 설치된 피아노를 보고 `move`를 쓰면 NPC가 그 피아노 앞으로 갑니다.

!!! note
    연주 중인 NPC가 피아노 가운데에서 2.5블록 안에 있으면 그 피아노는 다른 사람이 열지 못합니다.

## 옵션

NPC 파일 `plugins/Piano/npcs/<이름>.yml`의 항목입니다.
명령어와 `/piano admin`에서 바꾼 값도 이 파일에 저장됩니다.
직접 고친 파일은 서버를 켤 때와 `/piano reload`로 리로드할 때 읽습니다.

| 옵션 | 값 | 기본 | 설명 |
|---|---|---|---|
| `world` | 월드 이름 | | 서 있는 월드 |
| `x`, `y`, `z` | 숫자 | | 서 있는 자리 |
| `yaw` | 숫자 | | 바라보는 방향 |
| `skin` | 플레이어 이름, 스킨 주소, 텍스처 값 | `''` | 비우면 기본 모습 |
| `song` | 곡 이름 | `''` | 연주할 곡 |
| `part` | all, acc, melody, range | all | 맡을 파트 |
| `part-from` | 초 | 0.0 | `part`가 `range`일 때 구간의 시작 |
| `part-to` | 초 | 0.0 | 구간의 끝, 0은 곡 끝까지 |
| `instrument` | 악기 이름 | `play.default-sound` | 악기 |
| `effect` | default, 이펙트 이름 | default | 화음 이펙트, default는 `play.default-effect` |
| `range` | 1~256 | 32 | 소리가 들리는 거리 (블록) |
| `volume` | 5~100 | 100 | 음량 (%) |
| `loop` | true, false | false | 곡이 끝나면 처음부터 다시 |
| `sit` | true, false | false | 앉은 자세 |
| `playing` | true, false | | 연주 여부, true로 바꾸면 시작, false로 바꾸면 정지 |
| `nametag` | true, false, default | true | 머리 위 이름표 |
| `nametag-text` | 글자 256자 이하, default | `'{name}'` | 이름표 글자 |
| `nametag-height` | −1~3, default | 0.3 | 이름표를 머리 위로 띄우는 높이 (블록) |
| `now-playing` | true, false, default | true | 연주 중 이름표 아래에 "♪ 곡 제목" 표시 |
| `scale` | 0.25~4, default | 1.0 | 몸 크기 배율 |
| `glow` | true, false, default | false | 발광 테두리 |
| `glow-color` | 색 이름, default | white | 발광 색 |
| `hand` | 아이템 이름, default | `''` | 손에 든 아이템, 비우면 빈손 |

## 겉모습 옵션

`nametag`부터 `hand`까지가 겉모습 옵션입니다.

- 값이 `default`이면 `config.yml`의 `npc.defaults`에 있는 같은 이름의 값을 따릅니다.
- 위 표의 기본값은 `npc.defaults`의 초기값입니다.
- 겉모습 옵션은 명령어가 없으므로 NPC 파일, `/piano admin`의 NPC 화면, `npc.defaults`에서 바꿉니다.

| 항목 | 규칙 |
|---|---|
| `nametag-text`의 `{name}` | NPC 이름으로 바뀜 |
| `nametag-text`의 색 | `&a` 같은 & 코드, `<gold>` 같은 MiniMessage |
| `nametag-text`의 줄 나눔 | `\n` |
| `now-playing`의 곡 제목 | 곡 이름에서 폴더를 빼고 `_`를 공백으로 바꾼 것 |
| `glow-color` 예 | white, yellow, gold, red, light_purple, dark_purple, blue, aqua, green, dark_green, gray, black |
| `hand` 예 | `stick` |
| `npc.seat-offset` | 앉은 높이 보정 (−2~2, 기본 0.0) |

NPC 파일의 예는 [npcs](config/npcs.ko.md)에 있습니다.
