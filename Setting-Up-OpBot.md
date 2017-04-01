# Setting Up OpBot

[Page under construction]

#### Install OpBot

to be completed

#### Create a discord bot

to be completed

#### Grant the bot access to your server

Copy the following URL...

```
https://discordapp.com/api/oauth2/authorize?client_id=<bot user id here>&scope=bot&permissions=0
```

Replace \<bot user id> with the user id obtained in *Create a discord bot*.

While logged into discord start a browser and paste the resulting URL into the browser.
This will take you to a page that will allow you to grant the bot access to your server.


Then assign a role to the bot user that contains the 'Manage Messages' permission.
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

