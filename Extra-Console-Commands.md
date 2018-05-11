# Discord Bot API - JDA

The bot api is an amazingly simple to use api for developers to easily make and use for there own Minecraft Discord bots.

# Discord Bot default Commands

The Discord Bot API comes with some easy to use default console commands. To use these you just need to add a new instance of these commands. The commands are, Broadcast, Help, and Stop.

```JAVA
bot.addConsoleCommand(new BroadcastConsoleCommand(bot));
bot.addConsoleCommand(new HelpConsoleCommand(bot));
bot.addConsoleCommand(new StopConsoleCommand(bot));
```