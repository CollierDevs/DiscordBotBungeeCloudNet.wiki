## Frequently asked questions
Simple Questions, simple fixes.

### How do I get the bot token?
**Step one:** Go to the [discord developer applications](https://discordapp.com/developers/applications/) page

**Step two:** 
Click the new application button and call it whatever you want. 
> This is the application name and if not changed will also be the bots username.

**Step three:**
Click on the Bot button and click add bot and confirm you want to do this

**Step four:** 
Under token click the copy button and paste it in your plugin configuration file
> **WARNING: Never, ever, show anyone this token. 
This is your bots PASSWORD and LOGIN. Anyone with access to this token can run there code on it and do malicious things such as banning everyone, giving themselves roles, etc.** 

```yaml
#settings
prefix: "&8[&6DiscordBot&8] "
bot-token: "" #Insert the token between the double quotes
discordBotActivityType: "listening"
discordBotActivity: "!help"
streamingLink: ""
verifycommand: "discord"
syncNickName: true
```

**Step five:** Save the file and restart the server, you should be good to go!