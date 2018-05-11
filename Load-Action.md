# Discord Bot API - JDA

The bot api is an amazingly simple to use api for developers to easily make and use for there own Minecraft Discord bots.

# Discord Bot load action

The discord bot takes time to load up, so if you are trying to set things like game playing or send messages you should use the load action. The load action can be set using a runnable in `Bot#setLoadAction(Runnable run)`. It is super easy to setup a simple test message to be sent on load in a custom channel, and setting the bot's game playing.

```JAVA
bot.setLoadAction(() -> {
	bot.setGame("Super cool test game");
	bot.getBot().getGuildById(356580806333825035L).getTextChannelById(356580806820626432L).sendMessage("Test").queue();
});
```