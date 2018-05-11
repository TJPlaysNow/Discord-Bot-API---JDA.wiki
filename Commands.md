# Discord Bot API - JDA

The bot api is an amazingly simple to use api for developers to easily make and use for there own Minecraft Discord bots.

# The Bot Commands

Adding commands to your discord bot is super easy! All you need to do is call the method `Bot#addCommand(ProgramCommand command)`. This method makes adding custom commands super simple.

In this example create a new class and name it `PingCommand`. We are going to make a simple ping pong command. The command class needs to extend the `ProgramCommand` class.

```JAVA
public class PingCommand extends ProgramCommand {
	
	@Override
	public String getLabel() {
		return null;
	}
	
	@Override
	protected boolean run(User user, MessageChannel channel, Guild guild, String label, List<String> args) {
		return false;
	}
}
```

Now that we have the base lets set the label to ping and lets add the `getDescription` method. The description can just be something simple explaining what the command does.

```JAVA
public class PingCommand extends ProgramCommand {
	
	@Override
	public String getLabel() {
		return "ping";
	}
	
	@Override
	public String getDescription() {
		return "A simple Ping Pong command";
	}
	
	@Override
	protected boolean run(User user, MessageChannel channel, Guild guild, String label, List<String> args) {
		return false;
	}
}
```

Now we need to work on what happens when the command is run. We want to print a message to the channel the command was received in, so we will do a `sendMessage`, now to actually send the message we will use `complete()`. The complete sends the message by blocking the current thread until we send the message, it should only be used in cases where you want to get the return of `complete()`. Then we will want to return true so that way the command message gets deleted.

```JAVA
@Override
protected boolean run(User user, MessageChannel channel, Guild guild, String label, List<String> args) {
	channel.sendMessage("Pong").complete();
	return true;
}

```

Now lets make this work a little better. First thing, since we don't actually need the return of `complete()` we are going to use `queue()`. With this we are also going to delete the Pong message after the delete time by adding the `delete()` inside of the `queue()`'s args.

```JAVA
@Override
protected boolean run(User user, MessageChannel channel, Guild guild, String label, List<String> args) {
	channel.sendMessage("Pong").queue(delete());
	return true;
}
```

If you want to change the time it takes for it to delete the message you can override `getDeleteTime()` for a different amount of seconds.

### And that's a discord command made!