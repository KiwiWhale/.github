<div align="center">

<a href="https://kiwiwhale.github.io/kiwi/"><img src="https://raw.githubusercontent.com/KiwiWhale/kiwi/main/assets/banner.png" alt="kiwi: Discord bots, made simple." width="100%"></a>

<h1>KiwiWhale</h1>

<p><b>Discord bots in Kotlin, made simple</b></p>

<p><a href="README.md">English</a> | <a href="README.ko.md">한국어</a></p>

</div>

KiwiWhale builds **kiwi**, a coroutine-native Discord bot framework, and bots made with it.

## Projects

| Repository | Description |
|---|---|
| [**kiwi**](https://github.com/KiwiWhale/kiwi) | Annotate a function and it becomes a command, a button or a task. Testable without Discord. |
| [**kiwi-music**](https://github.com/KiwiWhale/kiwi-music) | A music bot built on kiwi and Lavalink. Lyrics follow the song as it plays. |

## A quick look

```kotlin
@Component
class Commands {
    @Command("ping", "Check that the bot is alive")
    fun ping() = "pong"
}
```

That is a working `/ping` command, with nothing to register.

## Links

- [Documentation](https://kiwiwhale.github.io/kiwi/)
- [Maven Central](https://central.sonatype.com/artifact/io.github.kiwiwhale.kiwi/kiwi-core)
- [IntelliJ plugin](https://plugins.jetbrains.com/plugin/37965-kiwi-bot-framework)
- [Bugs and suggestions](https://github.com/KiwiWhale/kiwi/issues)
