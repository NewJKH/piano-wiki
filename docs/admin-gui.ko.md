# 관리 화면

관리 화면은 게임 안에서 `/piano admin`으로 열며, `piano.admin` 권한이 필요합니다. 바꾼 값은 바로 적용되고 명령어와 같은 파일에 저장됩니다.

## 클릭 규칙

고르는 항목은 좌클릭이 다음 값, 우클릭이 이전 값입니다. 숫자 항목은 좌클릭으로 올리고 우클릭으로 내리며, Shift+클릭은 5배입니다. 켜고 끄는 항목은 어느 클릭이든 전환되고, 예외는 각 화면의 표에 있습니다.

버튼에 마우스를 올리면 설명, 허용값, 현재 값이 표시되며, 화살 "뒤로"는 이전 화면으로 갑니다.

## 채팅 입력

아래 버튼은 값을 채팅으로 받습니다. 누르면 화면이 닫히고, 입력한 내용은 채팅에 올라가지 않습니다. `취소` 또는 `cancel`은 입력을 취소합니다.

| 입력 | 버튼 |
|---|---|
| 무대 이름 | 무대 목록의 "새 무대" |
| NPC 이름 | NPC 목록의 "새 NPC" |
| 부분 구간 | NPC 화면의 "파트" Shift+클릭 |
| 스킨 | NPC 화면의 "스킨" |
| 이름표 글자 | NPC 화면의 "이름표 글자" |

## 처음 화면

| 버튼 | 동작 |
|---|---|
| 무대 목록 | 무대 목록 화면 열기. 무대 개수 표시 |
| NPC 목록 | NPC 목록 화면 열기. NPC 수 표시 |
| 곡 목록 | 곡 목록 화면 열기. 곡 개수 표시 |
| 설정 | `config.yml` 설정 화면 열기 |
| 닫기 | 화면 닫기 |

## 무대 목록

| 버튼 | 동작 |
|---|---|
| 무대 | 범위, 화음 이펙트, 피아노 수 표시. 클릭하면 무대 화면 열기. 최대 45개 표시 |
| 새 무대 | 이름을 채팅으로 입력. 무대 범위 지팡이 지급 |
| 뒤로 | 처음 화면 |

## 무대 범위 지팡이

지팡이는 "새 무대"와 "범위 다시 지정"에서 지급됩니다. 좌클릭한 블록이 첫 모서리, 우클릭한 블록이 둘째 모서리입니다. 두 모서리를 찍으면 무대가 생성되거나 범위가 바뀌며, 지팡이는 사라지고 그 무대의 화면이 열립니다.

두 모서리의 높이 차가 4블록 미만이면 위로 8블록이 더해집니다. 두 모서리의 월드가 다르면 지정이 초기화되며, 인벤토리에 빈 칸이 없으면 지팡이가 지급되지 않습니다.

## 무대 화면

옵션의 뜻과 허용값은 [무대 파일](config/stages.ko.md)에 있습니다.

| 버튼 | 옵션 | 동작 |
|---|---|---|
| 빛 막대 | `bars` | 좌 다음, 우 이전 |
| 막대 색 방식 | `color` | 좌 다음, 우 이전 |
| 한 가지 색 | `single` | 좌 다음 염료 색, 우 이전 염료 색 |
| 막대 높이 | `height` | 좌 +1, 우 -1, Shift ±5 |
| 막대 속도 | `speed` | 좌 +1, 우 -1, Shift ±5 |
| 건반 폭 | `width` | 좌 +1, 우 -1, Shift ±5 |
| 막대가 보이는 거리 | `range` | 좌 +8, 우 -8, Shift ±40 |
| 화음 음 개수 | `chord-notes` | 좌 +1, 우 -1, Shift ±5 |
| 화음 시간 간격 | `chord-ms` | 좌 +50, 우 -50, Shift ±250 |
| 화음 이펙트 | `chord-effect` | 좌 다음, 우 이전 |
| 화음 차임 소리 | `chord-sound` | 좌 다음, 우 이전 |
| 화음 이펙트 세기 | `intensity` | 좌 +1, 우 -1 |
| 반응 대상 | `who` | 좌 다음, 우 이전 |
| 상시 반짝임 | `ambient` | 좌 다음, 우 이전 |
| 반짝임 양 | `ambient-density` | 좌 +1, 우 -1 |
| 반짝임 종류 | `ambient-style` | 좌 다음, 우 이전 |
| 피아노 설치 한도 | `max-pianos` | 좌 +1, 우 -1, Shift ±5. 0에서 내리면 default |

| 버튼 | 동작 |
|---|---|
| 무대 정보 | 월드, 범위, 피아노 수, 파일 경로 표시. 클릭 동작 없음 |
| 범위 다시 지정 | 지팡이 지급. 두 모서리를 찍으면 범위 변경, 빛 막대 자리 재설정 |
| 막대 자리를 내 위치로 | 빛 막대 자리를 내 머리 위로 이동. 보는 방향의 왼쪽이 낮은 음 |
| 막대 자리 자동 | 무대 안 피아노 위로 재설정. 피아노가 없으면 바닥 가운데 |
| 미리 보기 | 화면을 닫고 음계와 화음 이펙트를 한 번 표시. `/piano stage test`와 같음. 무대 안에서만 보임 |
| 삭제 | 확인 화면 열기. "삭제"는 무대와 파일 삭제. "취소"는 무대 화면 |
| 뒤로 | 무대 목록 |

!!! warning
    삭제는 되돌릴 수 없습니다.

## NPC 목록

| 버튼 | 동작 |
|---|---|
| NPC | 곡, 파트, 악기, 위치 표시. 연주 중이면 이름 뒤에 "(연주 중)". 클릭하면 NPC 화면 열기. 최대 45명 표시 |
| 모두 재생 | 곡이 있는 모든 NPC를 동시에 시작 |
| 새 NPC | 이름을 채팅으로 입력. 내 위치에 생성. 설치된 피아노를 보고 있으면 그 앞. NPC 화면 열기 |
| 모두 정지 | 모든 NPC의 연주 정지 |
| 뒤로 | 처음 화면 |

## NPC 화면

옵션의 뜻과 허용값은 [NPC 파일](config/npcs.ko.md)에 있습니다.

| 버튼 | 옵션 | 동작 |
|---|---|---|
| 곡 | `song` | 곡 고르기 화면 열기. 곡을 누르면 그 곡으로 지정 |
| 파트 | `part` | 좌 다음, 우 이전 (전체, 반주, 메인). Shift+클릭은 부분 구간을 채팅으로 입력 |
| 악기 | `instrument` | 좌 다음, 우 이전 |
| 이펙트 | `effect` | 좌 다음, 우 이전. default 포함 |
| 소리 거리 | `range` | 좌 +8, 우 -8 (1~256) |
| 음량 | `volume` | 좌 +10, 우 -10 (5~100) |
| 반복 | `loop` | 전환 |
| 앉기 | `sit` | 전환 |
| 피아노 탐색 반경 | `piano-search-radius` | 좌 +4, 우 -4 (1~64). Shift+클릭은 default |
| 연주 후 복귀 | `return-home` | 전환. Shift+클릭은 default |
| 스킨 | `skin` | 플레이어 이름, 스킨 주소, 텍스처 값을 채팅으로 입력. `-`는 기본 모습 |
| 이름표 | `nametag` | 좌 다음, 우 이전 (default, true, false) |
| 이름표 글자 | `nametag-text` | 채팅으로 입력. `-`는 default |
| 이름표 높이 | `nametag-height` | 좌 +0.1, 우 -0.1. Shift+클릭은 default |
| 연주 중 표시 | `now-playing` | 좌 다음, 우 이전 (default, true, false) |
| 크기 | `scale` | 좌 +0.1, 우 -0.1. Shift+클릭은 default |
| 발광 | `glow` | 좌 다음, 우 이전 (default, true, false) |
| 발광 색 | `glow-color` | 좌 다음 색, 우 이전 색. default 포함 |
| 손에 든 아이템 | `hand` | 좌클릭은 내가 손에 든 아이템. 우클릭은 빈손. Shift+클릭은 default |

부분 구간은 `0:30 1:15`처럼 시작과 끝을 초 또는 분:초로 띄어 적습니다. 끝을 생략하면 곡 끝까지입니다.

| 버튼 | 동작 |
|---|---|
| 여기로 이동 | NPC의 원래 자리를 내 위치로 변경. 설치된 피아노를 보고 있으면 그 앞 |
| 재생 / 정지 | 연주 시작, 정지. 곡이 없거나 탐색 반경 안에 빈 피아노가 없으면 시작하지 않음 |
| 삭제 | 확인 화면 열기. "삭제"는 NPC와 파일 삭제 |
| 파일 | 파일 경로 표시. 클릭 동작 없음 |
| 뒤로 | NPC 목록 |

## 곡 목록

| 버튼 | 동작 |
|---|---|
| 곡 | 음 개수 표시. 클릭하면 나에게 시험 재생. `/piano auto <곡>`과 같음 |
| 이전 쪽 / 다음 쪽 | 한 쪽에 45곡 |
| 시험 재생 정지 | 시험 재생 정지 |
| 뒤로 | 처음 화면 |

NPC 화면의 "곡"에서는 같은 목록이 "곡 고르기"로 열립니다. 곡을 누르면 그 NPC의 곡으로 지정되며, "뒤로"는 NPC 화면으로 갑니다.

## 설정

바꾼 값은 바로 `config.yml`에 저장됩니다. 항목의 뜻은 [config.yml](config/config-yml.ko.md)에 있고, 표의 괄호 안은 화면에서 조절되는 범위입니다.

| 버튼 | 항목 | 동작 |
|---|---|---|
| 접속 시 피아노 아이템 지급 | `general.give-item-on-join` | 전환 |
| 기본 악기 | `play.default-sound` | 좌 다음, 우 이전 |
| 기본 이펙트 | `play.default-effect` | 좌 다음, 우 이전 |
| 낮은 / 중간 / 높은 화음 이펙트 | `effect.low` / `effect.mid` / `effect.high` | 좌 다음, 우 이전 |
| 낮은음 경계 / 높은음 경계 | `effect.low-max` / `effect.high-min` | ±1 (0~127) |
| 이펙트 음 개수 | `effect.notes` | ±1 (1~10) |
| 이펙트 시간 간격 | `effect.window-ms` | ±50 (20~2000) |
| 이펙트 범위 | `effect.size` | ±1 (1~64) |
| 이펙트 입자 수 | `effect.amount` | ±5 (0~300) |
| 자동 연주 최소 음량 | `auto.volume-min` | ±0.02 (0~1) |
| 피아노 자리 비움 시간 | `piano.lock-idle-seconds` | ±30 (0~3600) |
| 서버 전체 피아노 한도 | `piano.max-placed` | ±1 (0~1000) |
| 무대 기본 피아노 한도 | `stage.default-max-pianos` | ±1 (0~1000) |
| 무대 빛 막대 상한 | `stage.max-bars` | ±10 (10~1000) |
| 무대 반짝임 상한 | `stage.max-ambient` | ±100 (100~5000) |
| NPC 앉은 높이 보정 | `npc.seat-offset` | ±0.05 (-2~2) |
| 피아노 모델 방향 보정 | `piano.model-yaw-offset` | ±90 (0~270) |
| ItemsAdder 내보내기 | `resource-pack.itemsadder-export` | 전환 |
| ItemsAdder 자동 압축 | `resource-pack.itemsadder-auto-zip` | 전환 |
| Star Music Player 연결 | `smp.link` | 전환 |
| NPC 기본 이름표 | `npc.defaults.nametag` | 전환 |
| NPC 기본 연주 중 표시 | `npc.defaults.now-playing` | 전환 |
| NPC 기본 이름표 높이 | `npc.defaults.nametag-height` | ±0.1 (-1~3) |
| NPC 기본 크기 | `npc.defaults.scale` | ±0.1 (0.25~4) |
| NPC 기본 발광 | `npc.defaults.glow` | 전환 |
| NPC 기본 발광 색 | `npc.defaults.glow-color` | 좌 다음, 우 이전 |
| 권한: piano.use ~ piano.bypass (14개) | `permissions.use` ~ `permissions.bypass` | 좌 다음, 우 이전 (everyone, op, none) |

NPC 기본값은 모든 NPC에 바로 반영되며, 권한은 접속 중인 플레이어에게 바로 적용됩니다.

## 파일 전용 항목

아래 항목은 설정 화면에 없으며, `config.yml`을 고친 뒤 `/piano reload`로 적용합니다. `piano.anvils`는 `/piano set`, `/piano unset`으로 관리합니다.

| 항목 |
|---|
| `general.language` |
| `update.check` |
| `update.notify-ops` |
| `npc.invulnerable` |
| `npc.piano-search-radius` |
| `npc.return-home` |
| `npc.defaults.nametag-text` |
| `npc.defaults.hand` |
| `auto.midi-max-kb` |
| `auto.midi-max-notes` |
| `piano.sit` |
| `piano.camera` |
| `piano.camera-radius` |
| `piano.camera-height` |
| `piano.camera-seconds` |
| `resource-pack.mode` |
| `resource-pack.host` |
| `resource-pack.port` |
| `resource-pack.public-address` |
| `resource-pack.url` |
| `resource-pack.url-sha1` |
| `resource-pack.required` |
| `smp.join-notice` |
