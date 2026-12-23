# 권한

## 권한 목록

| 권한 | 허용 내용 | 기본 | 설정 항목 |
|---|---|---|---|
| `piano.use` | 피아노 열기와 연주. `/piano` 명령어, 피아노 아이템, 설치된 피아노 | everyone | `permissions.use` |
| `piano.sound` | 악기 변경. `/piano sound` | everyone | `permissions.sound` |
| `piano.effect` | 이펙트 변경. `/piano effect` | everyone | `permissions.effect` |
| `piano.sustain` | 서스테인 켜기, 끄기. `/piano sustain` | everyone | `permissions.sustain` |
| `piano.auto` | 자동 연주. `/piano auto` | everyone | `permissions.auto` |
| `piano.item` | 피아노 아이템 받기. `/piano item` | everyone | `permissions.item` |
| `piano.place` | 피아노 설치와 회수. `/piano model`, `place`, `remove`, `iaexport` | op | `permissions.place` |
| `piano.anvil` | 모루를 피아노로 지정, 해제. `/piano set`, `unset` | op | `permissions.anvil` |
| `piano.npc` | NPC 관리. `/piano npc` | op | `permissions.npc` |
| `piano.stage` | 무대 관리. `/piano stage` | op | `permissions.stage` |
| `piano.reload` | 설정 다시 읽기. `/piano reload` | op | `permissions.reload` |
| `piano.others` | 다른 플레이어를 대상으로 명령어 쓰기 | op | `permissions.others` |
| `piano.admin` | 관리 화면 `/piano admin`, 무대 범위 지팡이, 업데이트 알림, `/piano debug` | op | `permissions.admin` |
| `piano.bypass` | 다른 사람이나 NPC가 쓰는 피아노 열기 | none | `permissions.bypass` |

`piano.use`가 없는 플레이어는 `/piano`의 하위 명령어를 전부 쓰지 못하고, 접속할 때 지급되는 피아노 아이템도 받지 못합니다.

## permissions 설정

각 권한의 기본 대상은 [config.yml](config/config-yml.ko.md)의 `permissions` 항목에서 정합니다.

```yaml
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
```

값은 세 가지로, `everyone`은 모든 플레이어를, `op`는 OP를 대상으로 합니다. `none`은 권한 플러그인으로 그 권한을 받은 플레이어만 대상으로 삼기 때문에 OP도 기본으로는 받지 않습니다. 세 값 말고 다른 값을 적으면 이전 값이 유지되고 콘솔에 경고가 찍힙니다.

`config.yml`을 고친 뒤 `/piano reload`로 리로드하면 접속해 있는 플레이어에게도 바로 적용됩니다. [관리 화면](admin-gui.ko.md)의 설정 화면에서 권한 버튼으로 바꾸면 리로드 없이 바로 적용됩니다.

## 권한 플러그인

권한 플러그인에서 플레이어나 그룹에 직접 주거나 뺀 권한이 `permissions` 기본값보다 우선합니다.

## 다른 플레이어 대상

명령어의 플레이어 자리에 자기 이름이 아닌 이름을 적으면 다른 플레이어를 대상으로 한 명령으로 처리되고, 그 명령어의 권한 대신 `piano.others`를 확인합니다. 이름의 대소문자는 구분하지 않으며, 콘솔에서 쓸 때도 똑같이 검사합니다.

| 명령어 | 자기 자신 | 다른 플레이어 |
|---|---|---|
| `open`, `close` | 없음 | `piano.others` |
| `sound` | `piano.sound` | `piano.others` |
| `effect` | `piano.effect` | `piano.others` |
| `sustain` | `piano.sustain` | `piano.others` |
| `auto` | `piano.auto` | `piano.others` |
| `item` | `piano.item` | `piano.others` |
| `model` | `piano.place` | `piano.others`와 `piano.place` |

권한이 없으면 아래처럼 필요한 권한 이름이 메시지에 같이 나옵니다.

```text
권한이 없습니다. (piano.others)
```

## 알려진 한계

!!! warning
    연주 화면에서 스페이스(서스테인)와 `[`, `]`(악기) 키를 누를 때는 `piano.sustain`과 `piano.sound`를 확인하지 않습니다.
