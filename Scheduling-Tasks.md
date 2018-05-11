# Discord Bot API - JDA

The bot api is an amazingly simple to use api for developers to easily make and use for there own Minecraft Discord bots.

# Discord Bot scheduling

It is super easy to schedule tasks to run later with a bot. All you have to do is call `Bot#.addAction(Runnable run, Integer seconds)`. Scheduling events can be used in loads of different tasks, like deleting things, or broadcasting things, or so many other things. To send a test message a minute after launch just use this in your initialization method.

```JAVA
bot.addAction(() -> {
	bot.getBot().getGuildById(356580806333825035L).getTextChannelById(356580806820626432L).sendMessage("Test").queue();
}, 60);
```