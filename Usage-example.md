## Preparing the environment

Examples below will use the following imports:
```scala
import volk.discord.Discord
import volk.discord.bot.{Command, CreateMessage, SetPresence, SimpleMessage}
import volk.discord.gateway.DiscordBotConfig
import volk.discord.gateway.Intent._
import volk.discord.gateway.data.{Activity, ActivityType, Status}
import volk.discord.gateway.payload.event.{Event, MessageCreate}
```

and these variables
```scala
val intents: Intent = DIRECT_MESSAGES +++ GUILD_MESSAGES +++ MESSAGE_CONTENT

val config: DiscordBotConfig = DiscordBotConfig(
  "<your token>",
  intents
)
```

I will also define a function that will be handling a simple MessageCreate gateway event (you can define your own if you'd like):
```scala
def processMessage: PartialFunction[Event, IO[List[Command]]] = {
  case MessageCreate(message) if !message.author.isBot =>
    IO.pure(
      CreateMessage(
        message.channel_id,
        SimpleMessage(s"yooo you wrote '${message.content}'??? that's crazy!")
      ) :: Nil
    )
}
```

## Simple "Respond-to-messages' bot

If all you need is to simply react to gateway events, then use `Discord.simpleBot`.

```scala
val s: IO[Unit] = Discord.simpleBot(config)(processMessage)
```

## Concurrent "Respond-but-also-do-things-on-your-own-sometimes" bot

If you need to both respond to gateway events as well as create your own events outside of the bot, use `Discord.concurrentBot`.

```scala
val c: IO[Unit] = {
  for {
    commandTopic <- Topic[IO, Command]
    _ <- {
      val concurrentApp =
        for {
          _ <- IO.sleep(5.seconds)
          _ <- commandTopic.publish1(
            SetPresence(
              Activity("you", ActivityType.Watching, None),
              Status.online,
              afk = false
            )
          )
        } yield ()

      Discord.concurrentBot(config, commandTopic)(
        processMessage
      ) &> concurrentApp
    }
  } yield ()
}
```
