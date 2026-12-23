# API 시작하기

API는 `piano.api` 패키지, 이벤트는 `piano.api.event` 패키지에 있습니다.
현재 `PianoAPI.API_VERSION`은 `4`입니다.

## plugin.yml

| 키 | 용도 |
|---|---|
| `depend` | Piano가 꼭 있어야 하는 플러그인 |
| `softdepend` | Piano가 없어도 돌아가는 플러그인 |

```yaml
depend: [Piano]
```

```yaml
softdepend: [Piano]
```

`depend`, `softdepend` 둘 다 Piano가 먼저 로드됩니다.

## 빌드 설정

Maven 저장소에는 올라가 있지 않습니다.
`Piano-0.24.0.jar`를 프로젝트 `libs/` 폴더에 넣고 컴파일 전용 의존성으로 추가합니다.
Piano 클래스는 내 플러그인 jar에 포함하지 않습니다.

=== "Maven"

    ```xml
    <dependency>
      <groupId>piano</groupId>
      <artifactId>Piano</artifactId>
      <version>0.24.0</version>
      <scope>system</scope>
      <systemPath>${project.basedir}/libs/Piano-0.24.0.jar</systemPath>
    </dependency>
    ```

    `system` 스코프 의존성은 빌드된 jar에 포함되지 않습니다.

=== "Gradle"

    ```kotlin
    // build.gradle.kts
    dependencies {
        compileOnly(files("libs/Piano-0.24.0.jar"))
    }
    ```

    ```groovy
    // build.gradle
    dependencies {
        compileOnly files('libs/Piano-0.24.0.jar')
    }
    ```

## API 가져오기

Piano가 로드되면 `PianoAPI`가 Bukkit 서비스로 등록됩니다.

```java
import org.bukkit.Bukkit;
import piano.api.PianoAPI;

PianoAPI piano = Bukkit.getServicesManager().load(PianoAPI.class);
if (piano == null) {
    // Piano 플러그인이 켜져 있지 않습니다.
    return;
}
```

`PianoAPI.get()` 정적 메서드로 가져와도 같은 인스턴스입니다.

```java
PianoAPI piano = PianoAPI.get();   // Piano가 켜져 있지 않으면 null
```

- `softdepend`라면 널(null) 체크가 필요합니다.
- API는 내 플러그인의 `onEnable` 이후에 가져옵니다.
- Piano가 꺼지면 서비스 등록도 풀리므로 참조는 쓸 때마다 다시 가져옵니다.

## 버전 확인

`apiVersion()`은 서버에 설치된 Piano의 API 버전입니다.
`PianoAPI.API_VERSION`은 컴파일할 때 쓴 jar의 API 버전입니다.

```java
PianoAPI piano = Bukkit.getServicesManager().load(PianoAPI.class);
if (piano != null && piano.apiVersion() >= 4) {
    piano.npc("pianist").setLook("glow", "true");
}
```

| 버전 | 추가된 기능 |
|---|---|
| 1 | 악기, 곡, 음 하나 내기, 자동 연주, 피아노 화면, 이벤트 |
| 2 | `PianoNPC`, `npcs()`, `npc()`, `createNpc()`, `playTogether()`, `PianoNoteEvent.Source.NPC`, `PianoNoteEvent.getNpc()` |
| 3 | `PianoStage`, `stages()`, `stage()`, `stageAt()`, `createStage()`, `PianoStageChordEvent` |
| 4 | `PianoNPC.getLook()`, `PianoNPC.setLook()` |

## 호환 규칙

- 메서드와 이벤트는 추가만 합니다.
- `API_VERSION`은 기능이 추가될 때만 올라가고 내려가지 않습니다.
- 버전 2 이상에서 추가된 기능은 `apiVersion()`을 확인하고 씁니다.
- 서버의 Piano에 없는 메서드를 호출하면 에러가 납니다.

## 스레드 규칙

!!! warning
    API 메서드는 `PianoNPC`, `PianoStage` 메서드까지 전부 메인 스레드에서만 호출해야 합니다.

비동기 태스크에서는 메인 스레드로 넘겨서 호출합니다.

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
