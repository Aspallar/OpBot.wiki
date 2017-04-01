# Setting Up OpBot

[Page under construction]

#### Install OpBot

Compile the source or use the setup program from [here](https://1drv.ms/u/s!Am-y4kYkknw6ejHQeLvdxFdD8OE).

#### Create a discord bot

Go to discord your apps page https://discordapp.com/developers/applications/me

1. Click on 'New App'
2. Fill in the 'APP NAME' field with the name you wish to give to your bot. 'OpBot' is recommended but you can call it whatever you like.
3. Optionally specify an icon for the Bot by clicking on the circle below 'APP ICON'.
4. There is no need to specify a Redirect.
5. Click the 'Create App' button.
6. Click the 'Create a Bot User' button
7. You will get a warning message. Click the 'Yes, do it' button.
8. Click the 'click to reveal' link next to 'Token'.

Take a note of the 'Client ID' and the 'Token' (by copy and paste into notepad or equivalent)
you will need both of these later.

#### Grant the bot access to your server

Copy the following URL...

```
https://discordapp.com/api/oauth2/authorize?client_id=<bot client id&scope=bot&permissions=0
```

Replace \<bot client id> with the client ID obtained in *Create a discord bot*.

While logged into discord start a browser and paste the resulting URL into the browser.
This will take you to a page that will allow you to grant the bot access to your server.


In Discord assign a role to the bot user that contains the 'Manage Messages' permission.
The OpBot needs this in order to pin the operations message.

#### Enable developer mode in discord

Edit your account settings by clicking on the cog button next to your name in bottom left corner of discord. Go to the 'Appearance' section and tick the 'Developer Mode' check
box. This will enable the 'Copy ID' option in the right click context menu.

#### Create operations channel

If it doesn't already exist create the channel you wish to use as an operations planning channel. This is the channel OpBot will be active in.

#### Configure OpBot

Configure OpBot by editing the Opbot.exec.config file that is in OpBot's installation folder and modify the \<applicationSettings> section replacing the values with ones appropriate for your bot and discord server.

To obtain the IDs you to need right click on the appropriate object in discord and choose 'Copy ID', this will place the ID of the chosen object in the clipboard so that it can be pasted into the Opbot.exe.config file.

e.g.

To get the ID of a channel right click on the channel and choose 'Copy ID'.

To get the ID of a user right click on the user in the member list and choose 'Copy ID'.

You will also need the Authorization Token obtained when you created the bot.

See [OpBot Configuration](https://github.com/Aspallar/OpBot/wiki/OpBot-Configuration) for  details of the configuration entries you will need to complete.

#### Run OpBot

That's it. Run the OpBot.

