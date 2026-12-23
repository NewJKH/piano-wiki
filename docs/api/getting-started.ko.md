# API 시작하기

Piano는 다른 플러그인에서 음을 내고 곡을 재생하고 NPC와 무대를 다루는 API를 제공합니다. API는 `piano.api` 패키지에, 이벤트는 `piano.api.event` 패키지에 있으며 현재 `PianoAPI.API_VERSION`은 `4`입니다.

## plugin.yml

Piano가 꼭 있어야 하는 플러그인은 `plugin.yml`의 `depend`에, Piano가 없어도 돌아가야 하는 플러그인은 `softdepend`에 Piano를 적습니다. 어느 쪽에 적어도 Piano가 먼저 로드되기 때문에 `onEnable`에서 바로 API를 가져와도 됩니다.

```yaml
depend: [Piano]
```

```yaml
softdepend: [Piano]
```

## 빌드 설정

Piano는 Maven 저장소에 올라가 있지 않기 때문에 `Piano-0.24.0.jar`를 프로젝트 `libs/` 폴더에 넣고 컴파일 전용 의존성으로 추가합니다. 컴파일 전용이므로 Piano 클래스는 빌드된 플러그인 jar에 들어가지 않습니다.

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

`PianoAPI`는 Bukkit 서비스로 등록되므로 서비스 매니저에서 가져오고, Piano가 켜져 있지 않으면 `null`이 나옵니다.

```java
import org.bukkit.Bukkit;
import piano.api.PianoAPI;

PianoAPI piano = Bukkit.getServicesManager().load(PianoAPI.class);
if (piano == null) {
    // Piano 플러그인이 켜져 있지 않습니다.
    return;
}
```

`PianoAPI.get()` 정적 메서드로 가져와도 같은 인스턴스가 나옵니다.

```java
PianoAPI piano = PianoAPI.get();   // Piano가 켜져 있지 않으면 null
```

`softdepend`로 적은 플러그인은 Piano가 없을 수 있으므로 `null` 체크를 넣어야 합니다. Piano가 꺼지면 서비스 등록도 함께 풀리므로 참조를 필드에 오래 들고 있지 말고 쓸 때마다 다시 가져옵니다.

## 버전 확인

서버에 설치된 Piano가 컴파일할 때 쓴 jar보다 오래된 버전이면 없는 메서드를 호출해 에러가 날 수 있습니다. `apiVersion()`은 서버에 설치된 Piano의 API 버전을 돌려주므로, 버전 2 이상에서 추가된 기능은 아래처럼 이 값을 확인한 뒤 호출합니다. 메서드와 이벤트는 추가만 되고 `API_VERSION`은 내려가지 않기 때문에 한 번 확인한 기능은 이후 버전에서도 그대로 쓸 수 있습니다.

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

## 스레드 규칙

!!! warning
    API 메서드는 `PianoNPC`, `PianoStage` 메서드까지 전부 메인 스레드에서만 호출해야 합니다.

비동기 태스크에서 API를 써야 하면 아래처럼 메인 스레드로 넘겨서 호출합니다.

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
