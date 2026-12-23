# NPC

사람 모양 NPC가 곡을 연주하며, 바닐라 마네킹 엔티티라 다른 플러그인은 필요 없습니다. `piano.npc` 권한(기본 OP)이 필요하고, 이름은 한글, 영문, 숫자, 밑줄 1~16자입니다. NPC 하나는 `plugins/Piano/npcs/<이름>.yml` 파일 하나에 저장됩니다.

NPC는 피해, 넉백, 불, 끈을 받지 않으며, `config.yml`의 `npc.invulnerable`을 `false`로 바꾸면 받습니다.

## 만들기

```text
/piano npc create <이름> [스킨]
```

```text
/piano npc create pianist
```

NPC는 내 위치에 내가 보는 방향으로 생성됩니다. 설치된 피아노(6블록 안)를 바라보고 있으면 그 피아노 앞에 건반을 향해 생성됩니다. 스킨을 생략하거나 `-`로 적으면 기본 모습입니다.

```text
/piano npc create <이름> <스킨|-> <월드> <x> <y> <z> [방향]
```

콘솔에서는 월드와 좌표를 함께 적습니다. 방향은 yaw 값이며 0은 남쪽, 90은 서쪽, 180은 북쪽, 270은 동쪽이고, 생략하면 0입니다.

## 스킨 형식

스킨은 플레이어 이름(영문, 숫자, 밑줄 1~16자), `http://textures.minecraft.net/texture/...` 꼴의 스킨 파일 주소, base64 텍스처 값 중 하나입니다. 만든 뒤에는 `/piano admin`의 NPC 화면이나 NPC 파일의 `skin`에서 바꿉니다.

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

구간의 시작과 끝은 초 또는 분:초이며, 끝은 시작보다 뒤여야 하고 생략하면 곡 끝까지입니다. 연주 중에 곡을 바꾸면 새 곡으로 다시 시작하며, 구간은 다음 연주부터 적용됩니다. 파트 이름은 `all`, `acc`, `melody`, `range`도 되고, 메인과 반주의 기준은 [자동 연주·MIDI](auto-play.ko.md)에 있습니다.

## 재생, 정지, 반복

| 명령어 | 설명 |
|---|---|
| `/piano npc play <이름...>` | 피아노로 이동해 연주 시작, 여럿이면 같은 순간에 시작 |
| `/piano npc play all` | 모든 NPC를 동시에 시작 |
| `/piano npc stop <이름...>` | 정지 |
| `/piano npc stop all` | 모든 NPC 정지 |
| `/piano npc loop <이름> [on\|off]` | 반복 연주, 값을 생략하면 전환 |

곡이 끝나면 2초 뒤에 멈추며, 반복이 켜져 있으면 처음부터 다시 연주합니다. 반복이 켜진 채 연주 중이던 NPC는 서버 재시작 뒤 처음부터 다시 연주합니다.

아래는 NPC 둘이 같은 곡의 반주와 메인을 나눠 같은 순간에 시작하는 예이며, 탐색 반경 안에 빈 피아노가 두 대 있어야 합니다.

```text
/piano npc create left
/piano npc create right
/piano npc song left twinkle
/piano npc song right twinkle
/piano npc part left 반주
/piano npc part right 메인
/piano npc play left right
```

## 피아노

NPC는 설치된 피아노에서만 연주하며, 연주를 시작하면 탐색 반경 안에서 가장 가까운 빈 피아노를 잡습니다. NPC는 건반 앞 자리로 걸어가 앉은 뒤 곡을 시작하고, 한 명령어로 시작한 NPC가 여럿이면 마지막 NPC가 앉은 뒤 함께 시작합니다. 소리, 이펙트, 무대 연출은 그 피아노에서 나옵니다.

반경 안에 피아노가 없으면 연주하지 않고 "주변에 피아노가 없습니다"가 표시되며, 플레이어나 다른 NPC가 쓰는 피아노는 그 이름과 함께 거부됩니다. NPC가 잡은 피아노를 플레이어가 우클릭하면 "○○ 님이 연주 중입니다"가 표시되고 화면은 열리지 않습니다.

정지하면 NPC는 피아노를 놓고 그 자리에 앉아 있으며, `return-home`이 `true`면 원래 자리로 걸어서 돌아갑니다. 잡은 피아노가 철거되면 연주가 멈춥니다.

| 명령어 | 설명 |
|---|---|
| `/piano npc radius <이름> <블록\|default>` | 피아노 탐색 반경 (1~64), default는 `npc.piano-search-radius` (기본 16) |
| `/piano npc piano <이름>` | 바라보는 설치 피아노(6블록 안)에 고정 |
| `/piano npc piano <이름> clear` | 고정 해제 |
| `/piano npc home <이름> [on\|off\|default]` | 연주 후 원래 자리로 복귀, 값을 생략하면 전환, default는 `npc.return-home` (기본 false) |

고정된 NPC는 탐색 반경과 관계없이 그 피아노만 쓰며, 그 피아노가 없거나 다른 월드에 있으면 연주하지 않습니다.

## 그 밖의 명령어

| 명령어 | 설명 |
|---|---|
| `/piano npc range <이름> <블록>` | 소리가 들리는 거리 (1~256) |
| `/piano npc volume <이름> <5~100>` | 음량 (%) |
| `/piano npc instrument <이름> <악기>` | 악기 |
| `/piano npc effect <이름> <이펙트>` | 화음 이펙트 |
| `/piano npc move <이름>` | 원래 자리를 내 위치로 변경 |
| `/piano npc sit <이름>` | 앉기와 서기 전환 |
| `/piano npc remove <이름>` | 삭제 |
| `/piano npc list` | 목록 |

무대 밖의 NPC 소리는 `range` 블록 안에서만 들리며, 가장자리로 갈수록 작아집니다. [무대](stages.ko.md) 안에서는 `range`와 관계없이 무대 전체에 들리고, 이펙트는 무대의 것이 나옵니다. 악기와 이펙트 이름은 [연주](playing.ko.md)와 같으며, 설치된 피아노를 보고 `move`를 쓰면 NPC가 그 피아노 앞으로 이동합니다.

## 옵션

NPC 파일 `plugins/Piano/npcs/<이름>.yml`의 항목이며, 명령어와 `/piano admin`에서 바꾼 값도 이 파일에 저장됩니다. 고친 파일은 `/piano reload`로 적용됩니다.

| 옵션 | 값 | 기본 | 설명 |
|---|---|---|---|
| `world` | 월드 이름 | | 원래 자리의 월드 |
| `x`, `y`, `z` | 숫자 | | 원래 자리 |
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
| `piano-search-radius` | 1~64, default | default | 피아노 탐색 반경 (블록), default는 `npc.piano-search-radius` |
| `piano` | `'월드 x y z'` | `''` | 고정할 피아노, 비우면 가장 가까운 빈 피아노 |
| `return-home` | true, false, default | default | 연주 후 원래 자리로 복귀, default는 `npc.return-home` |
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

`nametag`부터 `hand`까지가 겉모습 옵션이며, `default`면 `config.yml`의 `npc.defaults`에 있는 같은 이름의 값을 따릅니다. 겉모습 옵션은 명령어가 없으며, NPC 파일, `/piano admin`의 NPC 화면, `npc.defaults`에서 바꿉니다.

`nametag-text`의 `{name}`은 NPC 이름으로 치환되며, 색은 `&a` 같은 & 코드나 `<gold>` 같은 MiniMessage, 줄바꿈은 `\n`입니다. `now-playing`의 곡 제목은 곡 이름에서 폴더를 빼고 `_`를 공백으로 바꾼 값입니다.

`glow-color`는 white, yellow, gold, red, light_purple, dark_purple, blue, aqua, green, dark_green, gray, black 같은 색 이름, `hand`는 `stick` 같은 아이템 이름입니다. 앉은 NPC의 높이는 `config.yml`의 `npc.seat-offset`(−2~2, 기본 0.0)으로 보정합니다.

NPC 파일의 예는 [npcs](config/npcs.ko.md)에 있습니다.
