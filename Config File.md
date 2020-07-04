Hibiki relies on you to provide it with options and authentication data to run. This is fairly straight-forward, however some API keys are tricky to get.

## Editing
First, copy the example config file to another file called `config.js` by doing it manually or running `cp config.example.js config.js` on Linux/macOS. Once you've got this file made, you can start to edit it using your editor of choice.

You'll notice that a lot of values are pre-filled. It's recommended that you leave these as-is, but there's an explanation of what exactly everything does below. Once you have everything configured, you can move on to running the bot.

[➡ Next Page (Running)][1]

## Config Options
Required values are bolded.

### Bot options (bot)
  - logchannel - Channel ID that events such as guild add/removals & DMs will log to
  - homepage - The bots website (a URL or IP). Tells some commands where the dashboard is.
  - owners - Privileged owner IDs, separated with commas. Grant with caution.
  - **prefixes** - An array of prefixes that the bot defaults to.
  - [status][2] - The type of status to set. You can leave this as default.
  - statuses - An array of statuses to switch through. You can leave this as default.
  - statusType - The type of status (playing, etc.) View the docs above. You can leave this as default.
  - statusurl - The URL set if the statusType is streaming. You can leave this as default.
  - support - The support server invite code. Leave it as default.
  - [**token**][3] - The bot application's token. Keep this private.

### Color options (colors)
These options configure the default embed colors. You can leave this as default. or tweak them to your liking.

### Dashboard options (dashboard)
The dashboard won't be enabled unless these are properly set.
  - [cookiesecret][4] - A random secure secret for cookie generation. Keep this private.
  - secret - The bot application's oauth secret. Keep this private.
  - port - The port the dashboard should post to.
  - [redirect_uri][3] - Redirect URI set in the bot oauth redirect settings. `http://localhost:your_port/login/callback`

### Eris options (options)
These are any [Eris options][5] that will pass to the client.
  - defaultImageFormat - The default image format used. Leave as is.
  - defaultImageSize - The default image size used. Leave as is.
  - maxShards - The maximum amount of shards. You probably only need 1.

### API keys (keys)
You don't need any of these to run the base bot, but a few commands won't load without them. Things not listed should stay as their defaults.
  - [abuseipdb][6] - Used in the IPInfo command for abuse info
  - [dictionary][7] - Used in the define command for definitions
  - [fortnite][8] - Used to retrieve Fortnite stats from gametracker.
  - [github][9] - Read-only access token used to get user and repo info.
  - [maps][10] - Used for IP geolocation. IPinfo will still load without this.
  - [osu][11] - Used to retrieve osu! account and player information. 
  - [steam][12] - Used for the Steam and Steam monitoring commands.
  - [twitter][13] - Twitter [bearer token][14] used to retrieve account info.
  - [weather][15] - OpenWeatherMap API key for retrieving weather info.

### RethinkDB options (rethinkdb)
You can leave these as default, but you might have to tweak these depending on your setup.

### Voting (voting)
You won't be using any of this. Leave it as default.

[1]: https://github.com/smolespi/Hibiki/wiki/Running "Running"
[2]: https://abal.moe/Eris/docs/Client#function-editStatus "Eris Docs"
[3]: https://discord.com/developers/applications "Dev Portal"
[4]: https://passwordsgenerator.net/ "Password Generator"
[5]: https://abal.moe/Eris/docs/Client "Eris Docs"
[6]: https://www.abuseipdb.com/register?plan=free "AbuseIPDB"
[7]: https://dictionaryapi.com/products/api-collegiate-dictionary "Dictionary"
[8]: https://fortnitetracker.com/site-api "Fortnite"
[9]: https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token "PAT"
[10]: https://developers.google.com/maps/documentation/embed/get-api-key "Maps"
[11]: https://osu.ppy.sh/p/api "osu!"
[12]: https://steamcommunity.com/dev/apikey "Steam"
[13]: https://developer.twitter.com/en/apps/create "Twitter"
[14]: https://gearside.com/nebula/utilities/twitter-bearer-token-generator/ "Bearer Generator"
[15]: https://openweathermap.org/appid "OpenWeatherMap"