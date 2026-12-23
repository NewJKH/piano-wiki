# 설치

## 요구 사항

| 항목 | 값 |
|---|---|
| 서버 | Paper 26.4.1 (빌드 81에서 검증) |
| Java | 25 |
| 클라이언트 | Minecraft 26.4.1, 모드 없음 |
| 의존 플러그인 | 없음 (ItemsAdder는 선택) |

## 플러그인

1. `Piano-0.23.6.jar`를 서버의 `plugins` 폴더에 넣습니다.
2. 서버를 켭니다.

## 리소스팩

피아노 화면, 건반, 악기 소리, 피아노 모델은 `Piano-resourcepack-0.23.6.zip`에 들어 있습니다.

배포 방법은 셋 중 하나입니다.

| 방법 | 설명 |
|---|---|
| 서버 리소스팩 | `server.properties`의 `resource-pack`에 zip을 지정 |
| ItemsAdder | 플러그인이 팩 내용을 ItemsAdder 폴더로 내보냄 |
| 직접 넣기 | zip을 클라이언트의 `resourcepacks` 폴더에 넣고 설정에서 켬 |

!!! warning
    리소스팩이 없으면 건반이 보이지 않습니다.
    소리도 나지 않습니다.

!!! warning
    모루 화면을 바꾸는 다른 리소스팩과는 함께 쓰지 못합니다.

### ItemsAdder

서버에 ItemsAdder가 있으면 플러그인이 jar 안의 리소스팩을 `plugins/ItemsAdder/contents/piano/resourcepack/assets/`에 풉니다.

| 항목 | 값 | 기본 | 설명 |
|---|---|---|---|
| 내보내는 시점 | | | 서버 시작 5초 뒤, 플러그인 jar가 바뀌었을 때만 |
| `/piano iaexport` | | | 수동 내보내기 (권한 `piano.place`) |
| `resource-pack.itemsadder-export` | true, false | true | 자동 내보내기 |
| `resource-pack.itemsadder-auto-zip` | true, false | true | 내보낸 뒤 ItemsAdder의 `iazip` 실행 |

`itemsadder-auto-zip`이 `false`이면 콘솔에서 `iazip`을 실행합니다.

### 팩이 바꾸는 범위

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

`songs` 폴더가 처음 만들어질 때 곡 `twinkle`이 들어갑니다.

## 첫 실행

1. 서버를 켭니다.
2. `plugins/Piano/config.yml`이 만들어졌는지 확인합니다.
3. 리소스팩을 적용한 클라이언트로 접속합니다.
4. 키보드를 영문 입력 상태로 둡니다.
5. `/piano`를 입력합니다.

피아노 소리는 "주크박스/소리 블록" 음량 슬라이더를 따릅니다.

다음 문서는 [첫 피아노](first-piano.ko.md)입니다.
