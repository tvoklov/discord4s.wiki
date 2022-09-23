## Preparing the environment

Examples below will use the following imports:
```scala
import volk.discord.Discord
import volk.discord.Discord.EventProcessor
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

## Defining an event processing function

Any discord4s bot variation requires you to specify the logic for processing discord's gateway events. In short, these are events that discord sends to your bot when something happens. This could be user messages, username updates, servers adding your bot, etc.

The signature of an event processing function is `EventProcessor[F[_]]`, which is an alias for `PartialFunction[Event, F[List[Command]]]`. Because it is a partial function, you don't have to write a processor for every single event and you can also write different processor in different packages, chaining them with `.orElse()`.

Here is an example of a processor function that just echoes every message that a user sent:
```scala
import cats.effect.IO

def processMessage: EventProcessor[IO] = {
  case MessageCreate(message) if !message.author.isBot =>
    IO.pure(
      CreateMessage(
        message.channel_id,
        SimpleMessage(s"yooo you wrote '${message.content}'??? that's crazy!")
      ) :: Nil
    )
}
```

There are a couple of things to note

First is that the returned value is wrapped in an F[_] of some kind (in this case, a `cats.effect.IO`). This is done so that you could do impure actions, like query a database or write to a file. In the future, you will also be able to use the bot to do some querying from discord's api as well.

Secondly, the returned value is a list of commands, not just one of them. This is simply because some events might generate multiple commands, like when a server adds you you might want to both send a message to it's `#general` as well as add to the amount of servers you're in in your bot's status.

I'll be using the above function in the rest of the examples. Note that although I will be using cats-effect's IO, the functions of discord4s take any F[_] that has cats-effect's type classes implemented. So, if your effect library has interop with cats-effect, then you can use that library effect monad instead.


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

A note of warning - things like `sbt run` [can complicate the process of releasing resources](https://typelevel.org/cats-effect/docs/2.x/datatypes/ioapp#cancelation-and-safe-resource-release).