# Discord Bot API - JDA

The bot api is an amazingly simple to use api for developers to easily make and use for there own Minecraft Discord bots.

## Getting Started

### Downloading and setting up

First, you will need to get the latest version of the Discord Bot API from [Spigot](https://www.spigotmc.org/resources/discord-bot-api-jda.49783/).
Once you have that, you will need to create a new project in your IDE, this guide will show you how to do it in Eclipse.

Once you name the project, hit the next button, and then the Libraries tab at the top. Here you can add the external jar for the bot api and Spigot if you are making this a plugin. Hit Finish and you will be setup in Eclipse.

Now we need to setup the bot, go to https://discordapp.com/developers/applications/me and create a new App. After you name it and give it an avatar, hit create app. From there you will need to scroll down to where it says Create a Bot User, and hit yes do it. This will make the Discord App into a Bot. Now we want the bot to join your discord server. At the top of the page there is a Client ID, you will want to click that and copy it. From there you will want to go to https://discordapi.com/permissions.html and paste the id into the box that asks for it at the bottom, now check all the perms you want to give the bot, I'd suggest everything. Now click the link it has generated and add the bot to your Discord server. Now go back to the discordapp webpage and scroll down to the click to reveal token button, and save the bot's secret token for later use.

### Creating a Bot in the code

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

### Adding Commands

Creating a new command is super simple and easy! It works the same no matter how you are using the api. First we will call `Bot#addCommand(Command command);` and create a new Command from the interface. You can do this in a class implementing the interface as well.

The Code for a simple ping pong command:
```JAVA
bot.addCommand(new Command() {
	@Override
	public boolean run(User user, MessageChannel channel, Guild guild, String label, List<String> args) {
		channel.sendMessage("Pong!").queue(delete());
		return true;
	}
	@Override
	public Permission getPermissionNeeded() {
		return Permission.MESSAGE_WRITE;
	}
	@Override
	public String getLabel() {
		return "ping";
	}
	@Override
	public String getDescription() {
		return "A ping pong command.";
	}
});
```
There are several things to look at, first you may want to simply set up your command's Label, Permission, and Description. Once you have done that, you can work on the run method. The run method is called when the command is ran. If you send a message make sure you `.queue()` it and if you want it to be deleted after a set amount of time you can use `.queue(delete());`.

You can change the set amount of time by overriding `getDeleteTime()` like so:
```JAVA
@Override
public int getDeleteTime() {
	return 5;
}
```
The default time is 5 seconds.


### Making a Console Command

If you aren't running alongside minecraft it can be tricky getting a way to stop the bot or do other max administration work. Well, with a console command you can make those things easy.

To create a console command you will need to follow similar steps as creating a bot command. First you will need to call `Bot#addConsoleCommand(ConsoleCommand command);` and create a new Command from the interface. You can do this in a class implementing the interface as well.

The Code for a simple stop command:
```JAVA
bot.addConsoleCommand(new ConsoleCommand() {
	@Override
	public void run(String[] args) {
		System.out.println("Stopping the program.");
		System.out.println("");
		bot.logout();
	}
	@Override
	public String getLabel() {
		return "stop";
	}
	@Override
	public String getDescrition() {
		return "Stops the program properly.";
	}
	@Override
	public String getUsage() {
		return "stop";
	}
});
```
When making a custom command just remember to set everything up right. The Console Commands are fairly simple to use.

Something to note with console commands, if you are running alongside Minecraft a console command will turn into just a Minecraft command and you could as an OP run it in game using in this case `/stop` to stop well, the discord bot however the `/stop` command will also shutdown the server. But with other commands like a broadcast command you can broadcast a message using commands. In order to run the commands the user will need to have the permission `console.command`.

### Pre-made commands

There are several pre-made commands that you can use when you get the Bot API straight from the box. To set them up look at the code:
```JAVA
//Bot Commands
bot.addCommand(new HelpCommand(bot));
bot.addCommand(new MuteCommand(bot));
bot.addCommand(new UnmuteCommand(bot));
//Console Commands
bot.addConsoleCommand(new HelpConsoleCommand(bot));
bot.addConsoleCommand(new BroadcastConsoleCommand(bot));
bot.addConsoleCommand(new StopConsoleCommand(bot));
```
All of the commands require an instance of the bot so they can use things that you setup.