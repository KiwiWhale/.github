<div align="center">

<a href="https://kiwiwhale.github.io/kiwi/"><img src="https://raw.githubusercontent.com/KiwiWhale/kiwi/main/assets/banner.png" alt="kiwi: Discord bots, made simple." width="100%"></a>

<h1>KiwiWhale</h1>

<p><b>Kotlin으로 디스코드 봇을 쉽게 만듭니다</b></p>

<p><a href="README.md">English</a> | <a href="README.ko.md">한국어</a></p>

</div>

KiwiWhale은 코루틴 기반 디스코드 봇 프레임워크 **kiwi**와, kiwi로 만든 봇을 개발합니다.

## 프로젝트

| 저장소 | 설명 |
|---|---|
| [**kiwi**](https://github.com/KiwiWhale/kiwi) | 함수에 어노테이션을 붙이면 명령어, 버튼, 작업이 됩니다. 디스코드 없이 테스트할 수 있습니다. |
| [**kiwi-music**](https://github.com/KiwiWhale/kiwi-music) | kiwi와 Lavalink로 만든 음악 봇. 재생 중인 노래의 가사를 따라 보여줍니다. |

## 맛보기

```kotlin
@Component
class Commands {
    @Command("ping", "Check that the bot is alive")
    fun ping() = "pong"
}
```

따로 등록할 것 없이 `/ping` 명령어가 만들어집니다.

## 링크

- [문서](https://kiwiwhale.github.io/kiwi/)
- [Maven Central](https://central.sonatype.com/artifact/io.github.kiwiwhale.kiwi/kiwi-core)
- [IntelliJ 플러그인](https://plugins.jetbrains.com/plugin/37965-kiwi-bot-framework)
- [버그 제보 및 제안](https://github.com/KiwiWhale/kiwi/issues)
