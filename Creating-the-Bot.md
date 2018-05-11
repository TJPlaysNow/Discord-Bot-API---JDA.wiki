# Discord Bot API - JDA

The bot api is an amazingly simple to use api for developers to easily make and use for there own Minecraft Discord bots.

# The Bot Program

Now you will have already decided whether this bot is going to run alongside Minecraft or not, so follow the correct guide from here on out.

### Alongside Minecraft Bot

To start out, you will need to make your main plugin class. Now add a Bot variable and onEnable we will register the bot.

The Code:
```JAVA
public class PluginMain extends JavaPlugin {
	
	private Bot bot;
	
	@Override
	public void onEnable() {
		bot = new Bot("[TOKEN]", "[PREFIX]");
		bot.setBotThread(new ThreadSpigot(plugin));
		bot.setConsoleCommandManager(new CommandSpigotManager());
	}
}
```
Now we need to add a token and change the prefix. I tend to use ! as a prefix, and the token will be the thing you copied from the Discordapp webpage before.


That is the bot created!

### Contained Program Bot

To start out, you will need to make your main class. Now add a Bot variable and in the main method we will register the bot.

The Code:
```JAVA
public class Main {
	
	private static Bot bot;
	
	public static void main(String[] args) {
		bot = new Bot("[TOKEN]", "[PREFIX]");
		bot.setBotThread(new ThreadHandle());
		bot.setConsoleCommandManager(new CommandConsoleManager());
	}
}
```
Now we need to add a token and change the prefix. I tend to use ! as a prefix, and the token will be the thing you copied from the Discordapp webpage before.


That is the bot created!