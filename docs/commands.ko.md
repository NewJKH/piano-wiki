# 명령어

모든 명령어는 `/piano`로 시작하며, `piano.use` 권한이 필요합니다. 표의 권한 칸은 `piano.use`에 더해 검사하는 권한이고, `<>`는 필수 값, `[]`는 생략 가능한 값입니다. `[플레이어]`에 다른 플레이어를 적으면 그 명령어의 권한 대신 `piano.others`를 검사하며, 규칙은 [권한](permissions.ko.md)에 있습니다.

## 플레이어

| 명령어 | 권한 | 설명 |
|---|---|---|
| `/piano` | | 피아노 열기 |
| `/piano open [플레이어]` | | 피아노 열기 |
| `/piano close [플레이어]` | | 피아노 닫기 |
| `/piano sound [이름] [플레이어]` | `piano.sound` | 악기 변경. 이름을 생략하면 악기 목록 |
| `/piano effect [이름] [플레이어]` | `piano.effect` | 이펙트 변경. 이름을 생략하면 이펙트 목록 |
| `/piano sustain [플레이어]` | `piano.sustain` | 서스테인 켜기, 끄기 |
| `/piano item [플레이어]` | `piano.item` | 피아노 아이템 지급 |

악기와 이펙트 이름은 [연주](playing.ko.md)에 있습니다.

## 자동 연주

| 명령어 | 권한 | 설명 |
|---|---|---|
| `/piano auto <곡이름> [플레이어]` | `piano.auto` | 곡 자동 연주 |
| `/piano auto stop [플레이어]` | `piano.auto` | 자동 연주 정지 |

곡을 넣는 방법과 곡 이름 규칙은 [자동 연주](auto-play.ko.md)에 있습니다.

## 설치

| 명령어 | 권한 | 설명 |
|---|---|---|
| `/piano model [플레이어]` | `piano.place` | 설치용 피아노 아이템 지급. 다른 플레이어에게는 `piano.others`도 필요 |
| `/piano place <월드> <x> <y> <z> [south\|west\|north\|east]` | `piano.place` | 좌표에 피아노 설치. 방향은 건반이 향하는 쪽. 기본 south. 콘솔과 커맨드 블록 가능 |
| `/piano remove` | `piano.place` | 바라보는 설치 피아노 제거. 6블록 안. 아이템은 돌아오지 않음 |

## 모루

| 명령어 | 권한 | 설명 |
|---|---|---|
| `/piano set [x y z]` | `piano.anvil` | 바라보는 모루 또는 좌표의 모루를 피아노로 지정 |
| `/piano unset [x y z]` | `piano.anvil` | 모루의 피아노 지정 해제 |

## NPC

`/piano npc`만 입력하면 도움말이 표시되며, 명령어별 동작은 [NPC](npcs.ko.md)에 있습니다.

| 명령어 | 권한 | 설명 |
|---|---|---|
| `/piano npc create <이름> [스킨]` | `piano.npc` | 내 위치에 NPC 생성. 설치된 피아노를 보고 있으면 그 앞 |
| `/piano npc create <이름> <스킨\|-> <월드> <x> <y> <z> [방향]` | `piano.npc` | 좌표에 생성. 방향은 yaw 값. 콘솔 가능 |
| `/piano npc remove <이름>` | `piano.npc` | 삭제 |
| `/piano npc move <이름>` | `piano.npc` | 원래 자리를 내 위치로 변경 |
| `/piano npc sit <이름>` | `piano.npc` | 앉기, 서기 전환 |
| `/piano npc list` | `piano.npc` | 목록 |
| `/piano npc song <이름> <곡>` | `piano.npc` | 연주할 곡 |
| `/piano npc part <이름> <전체\|반주\|메인>` | `piano.npc` | 연주할 파트. 영문은 all, acc, melody |
| `/piano npc part <이름> 부분 <시작> [끝]` | `piano.npc` | 곡의 한 구간만 연주. 초 또는 분:초. 영문은 range |
| `/piano npc instrument <이름> <악기>` | `piano.npc` | 악기 |
| `/piano npc effect <이름> <이펙트>` | `piano.npc` | 화음 이펙트 |
| `/piano npc range <이름> <블록>` | `piano.npc` | 소리가 들리는 거리. 1~256 |
| `/piano npc volume <이름> <5~100>` | `piano.npc` | 음량(%) |
| `/piano npc play <이름...\|all>` | `piano.npc` | 가까운 빈 설치 피아노로 이동해 연주 시작. 여럿이면 동시에 시작 |
| `/piano npc stop <이름...\|all>` | `piano.npc` | 연주 정지 |
| `/piano npc loop <이름> [on\|off]` | `piano.npc` | 반복 연주. 값을 생략하면 전환 |
| `/piano npc radius <이름> <블록\|default>` | `piano.npc` | 피아노 탐색 반경. 1~64 |
| `/piano npc piano <이름> [clear]` | `piano.npc` | 바라보는 설치 피아노에 고정. clear는 해제 |
| `/piano npc home <이름> [on\|off\|default]` | `piano.npc` | 연주 후 원래 자리로 복귀. 값을 생략하면 전환 |

## 무대

`/piano stage`만 입력하면 도움말이 표시되며, 옵션 이름과 값은 [무대 파일](config/stages.ko.md)에 있습니다.

| 명령어 | 권한 | 설명 |
|---|---|---|
| `/piano stage pos1` | `piano.stage` | 내 위치를 첫 모서리로 지정 |
| `/piano stage pos2` | `piano.stage` | 내 위치를 둘째 모서리로 지정 |
| `/piano stage create <이름>` | `piano.stage` | pos1과 pos2로 무대 생성 |
| `/piano stage create <이름> <반경>` | `piano.stage` | 바라보는 설치 피아노 또는 가장 가까운 설치 피아노 주변으로 생성. 반경 2~64 |
| `/piano stage create <이름> <월드> <x1> <y1> <z1> <x2> <y2> <z2>` | `piano.stage` | 좌표로 생성. 콘솔 가능 |
| `/piano stage list` | `piano.stage` | 목록 |
| `/piano stage info <이름>` | `piano.stage` | 범위, 피아노 수, 모든 옵션 값 |
| `/piano stage remove <이름>` | `piano.stage` | 삭제 |
| `/piano stage anchor <이름>` | `piano.stage` | 빛 막대 자리를 내 위치와 방향으로 이동 |
| `/piano stage set <이름> <옵션> <값>` | `piano.stage` | 옵션 변경 |
| `/piano stage test <이름>` | `piano.stage` | 소리 없이 음계와 화음 이펙트 한 번 표시 |

## 관리

| 명령어 | 권한 | 설명 |
|---|---|---|
| `/piano admin` | `piano.admin` | [관리 화면](admin-gui.ko.md) 열기. 게임 안에서만 가능 |
| `/piano reload` | `piano.reload` | `config.yml`, 설치한 피아노, 무대 파일, NPC 파일, 언어 파일, `songs` 폴더 다시 읽기 |
| `/piano iaexport` | `piano.place` | 리소스팩을 ItemsAdder 폴더로 다시 내보내기 |
| `/piano debug` | `piano.admin` | 입력과 이펙트를 콘솔에 기록하는 디버그 로그 켜기, 끄기 |
