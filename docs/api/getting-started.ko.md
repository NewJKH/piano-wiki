# API 시작하기

Piano API는 다른 플러그인에서 음, 곡, NPC, 무대를 다룹니다. API는 `piano.api` 패키지, 이벤트는 `piano.api.event` 패키지에 있으며, 현재 `PianoAPI.API_VERSION`은 `5`입니다.

## plugin.yml

Piano가 꼭 필요한 플러그인은 `plugin.yml`의 `depend`에, 없어도 동작하는 플러그인은 `softdepend`에 Piano를 적습니다. 어느 쪽이든 Piano가 먼저 로드되며, API는 `onEnable`부터 가져옵니다.

```yaml
depend: [Piano]
```

```yaml
softdepend: [Piano]
```

## 빌드 설정

Piano는 Maven 저장소에 없습니다. `Piano-0.26.12.jar`를 프로젝트 `libs/` 폴더에 넣고 컴파일 전용 의존성으로 추가하며, Piano 클래스는 빌드된 jar에 들어가지 않습니다.

=== "Maven"

    ```xml
    <dependency>
      <groupId>piano</groupId>
      <artifactId>Piano</artifactId>
      <version>0.26.12</version>
      <scope>system</scope>
      <systemPath>${project.basedir}/libs/Piano-0.26.12.jar</systemPath>
    </dependency>
    ```

=== "Gradle"

    ```kotlin
    // build.gradle.kts
    dependencies {
        compileOnly(files("libs/Piano-0.26.12.jar"))
    }
    ```

    ```groovy
    // build.gradle
    dependencies {
        compileOnly files('libs/Piano-0.26.12.jar')
    }
    ```

## API 가져오기

`PianoAPI`는 Bukkit 서비스로 등록되며, 서비스 매니저에서 가져옵니다. Piano가 켜져 있지 않으면 `null`입니다.

```java
import org.bukkit.Bukkit;
import piano.api.PianoAPI;

PianoAPI piano = Bukkit.getServicesManager().load(PianoAPI.class);
if (piano == null) {
    // Piano 플러그인이 켜져 있지 않습니다.
    return;
}
```

`PianoAPI.get()` 정적 메서드도 같은 인스턴스를 반환합니다.

```java
PianoAPI piano = PianoAPI.get();   // Piano가 켜져 있지 않으면 null
```

`softdepend` 플러그인은 `null` 체크가 필요합니다. Piano가 꺼지면 서비스 등록도 해제되며, 참조는 쓸 때마다 다시 가져옵니다.

## 버전 확인

서버의 Piano가 컴파일에 쓴 jar보다 오래되면 없는 메서드를 호출해 에러가 납니다. `apiVersion()`은 서버에 설치된 Piano의 API 버전을 반환하며, 버전 2 이상의 기능은 아래처럼 이 값을 확인한 뒤 호출합니다. 메서드와 이벤트는 추가만 되고 `API_VERSION`은 내려가지 않습니다.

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
| 5 | `PianoNPC.getPiano()`, `PianoNPC.setPiano()` |

## 스레드 규칙

!!! warning
    API 메서드는 `PianoNPC`, `PianoStage` 메서드까지 전부 메인 스레드에서만 호출해야 합니다.

비동기 태스크에서는 아래처럼 메인 스레드로 넘겨 호출합니다.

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
