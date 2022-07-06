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
import cats.effect.IO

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

As you might have noticed, I'll be using the cats-effect IO, but the functions of discord4s take any F[_] that has cats-effect's type classes implemented. So, if your effect library has interop with cats-effect, then you can use it instead.


## Simple "Respond-to-events' bot

If all you need is to simply react to gateway events, then use `Discord.simpleBot`.

```scala
val s: IO[Unit] = Discord.simpleBot(config)(processMessage)
```

When the IO created above is executed, the discord bot becomes online, tries to run `processMessage` on every event it gets over the gateway(note that what events it gets depends on the intents in the config), and, if `processMessage` has logic for handling them, runs whatever commands that logic returns. If `processMessage` isn't defined for the incoming event, then that event is ignored.

## Concurrent "Respond-but-also-do-things-on-your-own-sometimes" bot

If you need to both respond to gateway events as well as create your own events outside of the bot, use `Discord.concurrentBot`. For example:
```scala
val c: IO[Unit] = {
  for {
    commandTopic <- Topic[IO, Command]
    _ <- {
      // some app that, for example, listens to http requests
      val concurrentApp =
        for {
          _ <- IO.sleep(5.seconds)
          // and tells your bot to switch its activity status
          _ <- commandTopic.publish1(
            SetPresence(
              Activity("you", ActivityType.Watching, None),
              Status.online,
              afk = false
            )
          )
        } yield ()

      // then we run the side app concurrently with the discord bot
      Discord.concurrentBot(config, commandTopic)(
        processMessage
      ) &> concurrentApp
    }
  } yield ()
}
```

The above app does the same thing that the Simple bot before it did, but also after 5 seconds it will set the bot's activity to "watching you".


## Stopping the bot

discord4s is built using cats-effect resources, so as long as your choice of effect library handles stopping effects/releasing resources properly then simply sending a stopping signal like SIGINT (ctrl+c in the terminal the bot's process is running in) should properly release the bot and tell discord it is now offline.

A note of warning - things like [`sbt run`](https://typelevel.org/cats-effect/docs/2.x/datatypes/ioapp#cancelation-and-safe-resource-release) can complicate the process of releasing resources.