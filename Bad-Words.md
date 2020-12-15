# Discord Bot API - JDA

The bot api is an amazingly simple to use api for developers to easily make and use for there own Minecraft Discord bots.

# Discord Bot bad words

The Discord Bot API comes with a super easy to use bad word filter, all you have to do is call `Bot#addBadWord(String badWord);`. It's super easy to add words to filter out of chat so your server can star sfw.

```JAVA
bot.addBadWord("poop");
```

You can easily change the way bad word handling is done by calling `Bot#setBadWordRun(Runnable run)`. It is recommended to only do this if you need it to be different. The default looks like this.

```JAVA
bot.setBadWordRun((event) -> {
	event.getMessage().delete().complete();
	Message message = event.getChannel().sendMessage("Watch your language " + event.getAuthor().getAsMention() + "!!").queue((message) -> {
		bot.addAction(() -> message.delete().queue(), 5);
	});
});
```