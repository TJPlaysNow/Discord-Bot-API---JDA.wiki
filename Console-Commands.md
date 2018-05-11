# Discord Bot API - JDA

The bot api is an amazingly simple to use api for developers to easily make and use for there own Minecraft Discord bots.

# The Console Commands

Adding console commands to your discord bot is super easy! All you need to do is call the method `Bot#.addConsoleCommand(ProgramCommandConsole command)`. This method makes adding custom console commands super simple.

In this example create a new class and name it `Setup`. We are going to make a simple setup command that sets the bot's game. The command class needs to extend the `ProgramCommandConsole` class.

```JAVA
public class Setup extends ProgramCommandConsole {
	@Override
	public String getLabel() {
		return null;
	}
	
	@Override
	public void run(String[] args) {
		
	}
}
```

Now that we have the base lets set the label to setup and lets add the `getDescription` method. The description can just be something simple explaining what the command does. We are then going to add a Constructor to the command and require the Bot as a variable. Make sure to save that variable outside of the constructor and use the `this.` to set the variable so we can use it in the run method.

```JAVA
public class Setup extends ProgramCommandConsole {
	
	private Bot bot;
	
	public Setup(Bot bot) {
		this.bot = bot;
	}
	
	@Override
	public String getLabel() {
		return "setup";
	}
	
	@Override
	public String getDescription() {
		return "A simple setup command.";
	}
	
	@Override
	public void run(String[] args) {
	
	}
}
```

Now that we have all of that setup, we can't forget we need to also override the `getUsage()` method. We are going to set that to be `<Game ...>`. The carrots '<>' surrounding a variable mean it is required. The 'Game ...' will refer that we are requiring a list of strings that make up the game's title, although it doesn't have to be a game that we specify.

```JAVA
@Override
public String getUsage() {
	return "<Game ...>";
}
```

Now lets work out the run method, we want to add all of the args together and set the bot to be playing that text.

```JAVA
@Override
public void run(String[] args) {
	bot.setGame(String.join(" ", args));
}
```

### And that's a console command made!