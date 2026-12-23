# API 시작하기

API 패키지는 `piano.api`입니다.
이벤트 패키지는 `piano.api.event`입니다.
현재 `PianoAPI.API_VERSION`은 `4`입니다.

## plugin.yml

| 키 | 쓰는 경우 |
|---|---|
| `depend` | Piano가 반드시 있어야 함 |
| `softdepend` | Piano 없이도 동작함 |

```yaml
depend: [Piano]
```

```yaml
softdepend: [Piano]
```

두 키 모두 Piano를 내 플러그인보다 먼저 켭니다.

## 빌드 설정

공개 Maven 저장소 아티팩트는 없습니다.
`Piano-0.23.5.jar`를 프로젝트의 `libs/` 폴더에 둡니다.
컴파일 전용으로 참조합니다.
Piano 클래스를 내 플러그인 jar에 넣지 않습니다.

=== "Maven"

    ```xml
    <dependency>
      <groupId>piano</groupId>
      <artifactId>Piano</artifactId>
      <version>0.23.5</version>
      <scope>system</scope>
      <systemPath>${project.basedir}/libs/Piano-0.23.5.jar</systemPath>
    </dependency>
    ```

    `system` 범위의 의존성은 결과 jar에 들어가지 않습니다.

=== "Gradle"

    ```kotlin
    // build.gradle.kts
    dependencies {
        compileOnly(files("libs/Piano-0.23.5.jar"))
    }
    ```

    ```groovy
    // build.gradle
    dependencies {
        compileOnly files('libs/Piano-0.23.5.jar')
    }
    ```

## API 얻기

Piano는 켜질 때 `PianoAPI`를 Bukkit 서비스로 등록합니다.

```java
import org.bukkit.Bukkit;
import piano.api.PianoAPI;

PianoAPI piano = Bukkit.getServicesManager().load(PianoAPI.class);
if (piano == null) {
    // Piano 플러그인이 켜져 있지 않습니다.
    return;
}
```

정적 메서드 `PianoAPI.get()`도 같은 값을 돌려줍니다.

```java
PianoAPI piano = PianoAPI.get();   // Piano가 켜져 있지 않으면 null
```

- `softdepend`로 쓰면 `null`을 처리합니다.
- 내 플러그인의 `onEnable` 이후에 얻습니다.
- Piano가 꺼지면 서비스 등록이 풀립니다.
- 참조는 필요할 때 다시 얻습니다.

## 버전 확인

`apiVersion()`은 서버에 설치된 Piano의 API 버전을 돌려줍니다.
`PianoAPI.API_VERSION`은 컴파일에 쓴 jar의 값입니다.

```java
PianoAPI piano = Bukkit.getServicesManager().load(PianoAPI.class);
if (piano != null && piano.apiVersion() >= 4) {
    piano.npc("pianist").setLook("glow", "true");
}
```

| 버전 | 추가된 것 |
|---|---|
| 1 | 악기, 곡, 음 하나 내기, 자동 연주, 피아노 화면, 이벤트 |
| 2 | `PianoNPC`, `npcs()`, `npc()`, `createNpc()`, `playTogether()`, `PianoNoteEvent.Source.NPC`, `PianoNoteEvent.getNpc()` |
| 3 | `PianoStage`, `stages()`, `stage()`, `stageAt()`, `createStage()`, `PianoStageChordEvent` |
| 4 | `PianoNPC.getLook()`, `PianoNPC.setLook()` |

## 호환 규칙

- 메서드와 이벤트는 추가만 됩니다.
- `API_VERSION`은 추가가 있을 때 올라갑니다.
- `API_VERSION`은 내려가지 않습니다.
- 버전 1보다 새로운 기능은 `apiVersion()`을 확인한 뒤 씁니다.
- 설치된 Piano에 없는 메서드를 부르면 오류가 납니다.

## 스레드 규칙

!!! warning
    모든 메서드는 서버 메인 스레드에서만 호출합니다.
    `PianoNPC`와 `PianoStage`의 메서드도 같습니다.

비동기 작업 안에서는 메인 스레드로 넘깁니다.

```java
Bukkit.getScheduler().runTask(plugin, () -> {
    PianoAPI piano = Bukkit.getServicesManager().load(PianoAPI.class);
    if (piano != null) piano.playSong(player, "twinkle");
});
```

## 관련 문서

- [PianoAPI](piano-api.ko.md)
- [PianoNPC](npc.ko.md)
- [PianoStage](stage.ko.md)
- [이벤트](events.ko.md)
- [예제](examples.ko.md)
