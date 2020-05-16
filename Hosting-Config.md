
## Bot Config Options
Required values are bolded. 
  - **logchannel** - The bot's logging channel; will log bot events such as guild adds &amp; removals.
  - homepage - The bot's website (either a URL or IP). Used to tell some commands where to link to; Dashboard resides here.
  - **owners** - An array of 'privelaged' Discord user IDs. These users have access to owner commands such as eval. Only give to trustworthy users.
  - **prefixes** - An array of the bot's default prefixes.
  - support - The support server code.
  - **token** - Your bot's application token. Keep this secret.

## Color Options
For these, you can just leave them as-is unless you wish to change them. They are required.
  - general - The main embed hex color.
  - error - The error embed's hex color.
  - success - The success embed's hex color.
  - pinboard - The pinboard embed's hex color.

## Dashboard Options
The dash will not be enabled unless the port &amp; cookiesecret are both filled out. Follow the [dashboard configuration][1] to learn how to set this up properly.
  - cookiesecret - A secure secret for cookies. Generate one using your browser or a password manager.
  - id - Your bot application's user ID.
  - secret - Your bot application's secret.
  - port - The port the Dashboard should listen on.
  - redirect_uri - The redirect URI set in your bot's application settings.

## Eris Options
Any [Eris Options][2] put here will be executed by the client. Leave the current ones as-is.
  - defaultImageFormat - The default image format.
  - defaultImageSize - The default image size.
  - maxShards - The amount of shards. You probably won't need this.

## API Keys
The bot will still function without these, as they aren't required. Some commands &amp; functionality will not load, however. Links to their respective websites &amp; an explanation for each is below.
  - [abuseipdb][3] - IP abuse information for IPinfo command
  - [dsn][4] - Sentry DSN that the bot will log errors to
  - [ipinfo][5] - IP information lookup for IPinfo command
  - [maps][6] - Google Maps images for IPinfo command
  - [topgg][7] - Top.gg API posting - keep it blank
  - [twitter][8] - Twitter Bearer token for the Twitter command
  - [weebsh][9] - Handles roleplay images. Will fallback to a single image without.
  - [dictionary][10] - Merriam-Webster collegiate API key for the define command.
  - [weather][11] - OpenWeatherMap API key for the weather command.
  - [osu][12] - osu! API key for the osu! command.
  - [steam][13] - Steam web API key for steam/monitoring commands.
  - [github][14] - GitHub personal access token for the GitHub command
  - [dbots][15] - discord.bots.gg API posting - keep it blank

## RethinkDB Options
It's recommended to leave these as-is, unless you're changing tables.
  - db - The main database used. Setup.js will use this.
  - marriages - Whether marriage index support should be enabled.
  - tables - A list of tables for Setup.js to create.

## Voting Options
Your instance won't probably be using this as only the official instance is allowed on top.gg.
  - auth - Webhook authorization code
  - port - Port for Voting.ext.js to listen on

[1]: https://github.com/smolespi/Hibiki/wiki/Hosting-Dashboard-Setup "Dashboard Setup"
[2]: https://abal.moe/Eris/docs/Client "Eris Docs"
[3]: https://www.abuseipdb.com/register?plan=free "AbuseIPDB"
[4]: https://docs.sentry.io/error-reporting/quickstart/?platform=node "Sentry"
[5]: https://ipinfo.io/signup "IPInfo.io"
[6]: https://developers.google.com/maps/documentation/embed/get-api-key "Maps"
[7]: https://top.gg/api/docs "top.gg"
[8]: https://gearside.com/nebula/utilities/twitter-bearer-token-generator/ "Twitter Bearer"
[9]: https://weeb.sh "weeb.sh"
[10]: https://dictionaryapi.com/products/api-collegiate-dictionary "Merriam-Webster"
[11]: https://openweathermap.org/appid "OpenWeatherMap"
[12]: https://osu.ppy.sh/p/api "osu!"
[13]: https://steamcommunity.com/dev/apikey "Steam"
[14]: https://help.github.com/en/github/authenticating-to-github/creating-a-personal-access-token-for-the-command-line "GitHub"
[15]: https://discord.bots.gg/docs/endpoints "dbots"