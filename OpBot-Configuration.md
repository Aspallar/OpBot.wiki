# OpBot Configuration

To configure OpBot edit the Opbot.exe.config file that is in OpBot's installation folder and modify the \<applicationSettings> section replacing the values with ones appropriate for your bot and discord server.

It looks like this...

```csharp
<applicationSettings>
    <OpBot.Properties.Settings>
        <setting name="OpBotUserId" serializeAs="String">
            <value>0</value>
        </setting>
        <setting name="OpBotChannel" serializeAs="String">
            <value>0</value>
        </setting>
        <setting name="OpBotToken" serializeAs="String">
            <value />
        </setting>
        <setting name="OperationFile" serializeAs="String">
            <value />
        </setting>
        <setting name="GreetingsChannelId" serializeAs="String">
            <value>0</value>
        </setting>
        <setting name="AdminUsers" serializeAs="Xml">
            <value>
                <ArrayOfString xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                    xmlns:xsd="http://www.w3.org/2001/XMLSchema">
                    <string>0</string>
                </ArrayOfString>
            </value>
        </setting>
    </OpBot.Properties.Settings>
</applicationSettings>
```

#### OpBotUserId

This is the user ID of OpBot.

e.g.
```csharp
<setting name="OpBotUserId" serializeAs="String">
    <value>204106894107148299</value>
</setting>
```

#### OpBotChannel

This is the ID of your operations planning channel. OpBot will only pay attention to messages posted in this channel and except for greetings will only post in this channel.

e.g.
```csharp
<setting name="OpBotChannel" serializeAs="String">
    <value>204106207092338155</value>
</setting>
```

#### OpBotToken

This is the authorization token for the bot as obtained from the My Apps page in discord.

e.g.
```csharp
<setting name="OpBotToken" serializeAs="String">
  <value>MAktMTA5ODk0mTA3MTQ4qjk5.w7Qe2g.161vRRlov1z7rIeRkI5o6qkhaRS</value>
</setting>
```
#### OperationFile

This is the name and path of the file that OpBot will use to store the current operation. OpBot will need write access to this folder/file.

e.g.
```csharp
<setting name="OperationFile" serializeAs="String">
    <value>c:\DiscordBotData\opbot.bin</value>
</setting>
```

#### GreetingsChannelId

Opbot can post a greeting to new members when they join the discord server. To enable this specify the ID of the channel you want the greeting to be posted in here. To disable greeting messages specify an ID of 0.

e.g.
```csharp
<setting name="GreetingsChannelId" serializeAs="String">
    <value>214106026561534304</value>
</setting>
```

#### AdminUsers

This section specifies the IDs of users that are allowed to use the purge command.

e.g.
```csharp
<setting name="AdminUsers" serializeAs="Xml">
  <value>
    <ArrayOfString xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:xsd="http://www.w3.org/2001/XMLSchema">
      <string>253631524149107041</string>
      <string>156661582349209001</string>
    </ArrayOfString>
  </value>
</setting>
```
            