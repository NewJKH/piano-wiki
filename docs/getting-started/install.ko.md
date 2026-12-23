# 설치

## 요구 사항

| 항목 | 값 |
|---|---|
| 서버 | Paper 26.4.1 (빌드 81에서 검증) |
| Java | 25 |
| 클라이언트 | Minecraft 26.4.1, 모드 없음 |
| 의존 플러그인 | 없음 (ItemsAdder는 선택) |

## 플러그인

1. `Piano-0.24.0.jar`를 서버의 `plugins` 폴더에 넣습니다.
2. 서버를 켭니다.

## 리소스팩

피아노 화면, 건반, 악기 소리, 피아노 모델은 리소스팩 `Piano-resourcepack-0.24.0.zip`에 들어 있습니다. 이 팩은 플러그인 jar 안에 함께 들어 있어서, 따로 올리지 않아도 플러그인이 플레이어에게 보내 줍니다.

보내는 방법은 `resource-pack.mode`로 정합니다. 기본값 `auto`는 ItemsAdder, Nexo, Oraxen 순서로 확인해 설치된 플러그인의 팩에 합치고, 셋 다 없으면 `send`로 동작합니다.

| 방법 | `resource-pack.mode` | 설명 |
|---|---|---|
| 플러그인이 보냄 | `send` | 플러그인이 추가 팩으로 직접 보냄 |
| ItemsAdder | `itemsadder` | 팩 내용을 ItemsAdder 폴더로 내보냄 |
| Nexo | `nexo` | 팩을 Nexo의 `pack/external_packs`에 넣음 |
| Oraxen | `oraxen` | 팩 내용을 Oraxen의 `pack/assets`에 넣음 |
| 끔 | `off` | 아무것도 하지 않음 |

### 플러그인이 보냄

팩 파일은 플러그인 내장 웹 서버가 내려 주므로 방화벽과 공유기에서 TCP 포트 8163을 열어야 합니다. 포트를 열 수 없으면 팩 zip을 외부에 올리고 그 주소를 `resource-pack.url`에 적습니다. 서버 팩과 별개인 추가 팩으로 보내기 때문에 `server.properties`에 이미 다른 리소스팩이 있어도 둘이 같이 적용됩니다.

| 항목 | 값 | 기본 | 설명 |
|---|---|---|---|
| `resource-pack.host` | true, false | true | 플러그인 내장 웹 서버로 팩을 내려 줌 |
| `resource-pack.port` | 포트 | 8163 | 웹 서버 포트 |
| `resource-pack.public-address` | auto, 도메인, IP | auto | 플레이어가 팩을 받는 주소, auto는 플레이어가 접속할 때 입력한 주소 |
| `resource-pack.url` | 주소 | '' | 외부 팩 주소, 적으면 웹 서버를 켜지 않음 |
| `resource-pack.url-sha1` | SHA-1 | '' | 외부 팩 파일의 SHA-1 |
| `resource-pack.required` | true, false | false | 팩을 거절한 플레이어를 킥함 |

포트가 이미 사용 중이면 콘솔에 경고가 찍히고 팩이 전송되지 않습니다. 플레이어가 팩을 받지 못하면 콘솔에 그 플레이어 이름과 상태가 찍힙니다. 추가 팩 전송은 서버 1.20.3 이상에서 동작합니다.

!!! warning
    리소스팩이 없으면 건반이 보이지 않고 소리도 나지 않습니다.

!!! warning
    모루 화면을 바꾸는 다른 리소스팩과는 같이 쓰지 못합니다.

### ItemsAdder

서버에 ItemsAdder가 있으면 플러그인이 jar 안의 리소스팩을 `plugins/ItemsAdder/contents/piano/resourcepack/assets/`에 풉니다. 내보내기는 플러그인 jar가 바뀌었을 때만 서버 시작 5초 뒤에 이뤄지며, 수동으로 다시 내보내려면 `/piano iaexport`(권한 `piano.place`)를 입력합니다.

| 항목 | 값 | 기본 | 설명 |
|---|---|---|---|
| `resource-pack.itemsadder-export` | true, false | true | 자동 내보내기 |
| `resource-pack.itemsadder-auto-zip` | true, false | true | 내보낸 뒤 ItemsAdder의 `iazip` 실행 |

`itemsadder-auto-zip`이 `false`이면 콘솔에서 `iazip`을 직접 실행합니다.

### 팩이 바꾸는 범위

다른 리소스팩과 겹치는지 확인할 때 보는 목록입니다.

| 항목 | 내용 |
|---|---|
| 네임스페이스 | `piano` |
| 소리 | `piano:<악기>.key.<midi>`, `piano:<악기>.sus.<midi>` |
| 모델 | `piano:upright`, `piano:blank` |
| 폰트 | `piano:hud`, `piano:gui` |
| 바닐라 파일 | 모루 화면 텍스처, `minecraft/lang/*.json`의 `container.repair`, `minecraft/font/default.json`의 문자 3개 |

## 만들어지는 파일

| 경로 | 내용 |
|---|---|
| `plugins/Piano/config.yml` | 전체 설정 |
| `plugins/Piano/lang/<코드>.yml` | 언어 파일 |
| `plugins/Piano/songs/` | 자동 연주 곡 (MIDI) |
| `plugins/Piano/cache/` | MIDI 변환 결과 |
| `plugins/Piano/pianos.yml` | 설치한 피아노 위치 |
| `plugins/Piano/stages/<이름>.yml` | 무대마다 파일 하나 |
| `plugins/Piano/npcs/<이름>.yml` | NPC마다 파일 하나 |

## 첫 실행

1. 서버를 켭니다.
2. `plugins/Piano/config.yml`이 만들어졌는지 확인합니다.
3. 리소스팩을 적용한 클라이언트로 접속합니다.
4. 키보드를 영문 입력 상태로 둡니다.
5. `/piano`를 입력합니다.

피아노 소리는 "주크박스/소리 블록" 음량 슬라이더를 따릅니다. 피아노를 설치하고 회수하는 방법은 [첫 피아노](first-piano.ko.md)에 있습니다.
