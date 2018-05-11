# Discord Bot API - JDA

The bot api is an amazingly simple to use api for developers to easily make and use for there own Minecraft Discord bots.

# Discord Bot default Commands

The Discord Bot API comes with some easy to use default commands. To use these you just need to add a new instance of these commands. The commands are, Help, Mute, and Unmute.

```JAVA
bot.addCommand(new HelpCommand(bot));
bot.addCommand(new Mute(bot));
bot.addCommand(new Unmute(bot));
```