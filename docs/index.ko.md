# Piano

Piano는 Paper 서버에서 모루 화면을 열어 키보드로 88건반 피아노를 연주하는 플러그인입니다. 화면과 건반, 소리가 모두 리소스팩에 들어 있어 클라이언트 모드는 필요 없습니다.

## 기능

| 기능 | 내용 |
|---|---|
| 건반 | 모루 화면에서 88건반(A0~C8) 연주 |
| 악기 | 13종 |
| 화음 이펙트 | 화음을 치면 나오는 파티클 |
| 자동 연주 | `songs` 폴더의 MIDI 파일 재생 |
| 무대 | 지정한 영역 안에서 나오는 빛 막대와 화음 이펙트 |
| NPC 연주자 | 사람 모양 NPC가 곡을 연주 |
| 관리자 GUI | `/piano admin` |
| 언어 | 4개 (`ko_kr`, `en_us`, `ja_jp`, `zh_cn`) |
| 개발자 API | `piano.api` 패키지 |

## 요구 사항

| 항목 | 값 |
|---|---|
| 서버 | Paper 26.4.1 (빌드 81에서 검증) |
| Java | 25 |
| 클라이언트 | Minecraft 26.4.1, 모드 없음 |
| 의존 플러그인 | 없음 (ItemsAdder는 선택) |

## 문서

| 문서 | 내용 |
|---|---|
| [설치](getting-started/install.ko.md) | 서버 버전, jar, 리소스팩 |
| [첫 피아노](getting-started/first-piano.ko.md) | 피아노 설치와 회수 |
| [연주](playing.ko.md) | 키 배치, 서스테인, 악기, 이펙트 |
| [자동 연주·MIDI](auto-play.ko.md) | `songs` 폴더, `/piano auto` |
| [무대](stages.ko.md) | 만들기, 옵션, 소리 규칙 |
| [NPC](npcs.ko.md) | 만들기, 곡, 파트, 겉모습 |
| [config.yml](config/config-yml.ko.md) | 전체 설정 |
| [명령어](commands.ko.md) | 모든 명령어 |
| [권한](permissions.ko.md) | 권한 목록과 기본값 |
| [관리자 GUI](admin-gui.ko.md) | `/piano admin` 화면 |
| [API](api/getting-started.ko.md) | 개발자 API |
| [FAQ](faq.ko.md) | 문제 해결 |

## Star Music Player

자동 연주에 쓸 MIDI 곡은 Star Music Player [Discord](https://discord.gg/zmVwZ4tj48)에서 400개 넘게 받습니다.
