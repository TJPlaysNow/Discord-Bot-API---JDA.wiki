# Discord Bot API - JDA

The bot api is an amazingly simple to use api for developers to easily make and use for there own Minecraft Discord bots.

## Getting Started

### Downloading and setting up

First, you will need to get the latest version of the Discord Bot API from [Spigot](https://www.spigotmc.org/resources/discord-bot-api-jda.49783/).
Once you have that, you will need to create a new project in your IDE, this guide will show you how to do it in Eclipse.

Once you name the project, hit the next button, and then the Libraries tab at the top. Here you can add the external jar for the bot api and Spigot if you are making this a plugin. Hit Finish and you will be setup in Eclipse.

Now we need to setup the bot, go to https://discordapp.com/developers/applications/me and create a new App. After you name it and give it an avatar, hit create app. From there you will need to scroll down to where it says Create a Bot User, and hit yes do it. This will make the Discord App into a Bot. Now we want the bot to join your discord server. At the top of the page there is a Client ID, you will want to click that and copy it. From there you will want to go to https://discordapi.com/permissions.html and paste the id into the box that asks for it at the bottom, now check all the perms you want to give the bot, I'd suggest everything. Now click the link it has generated and add the bot to your Discord server. Now go back to the discordapp webpage and scroll down to the click to reveal token button, and save the bot's secret token for later use.