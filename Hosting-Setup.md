First, you'll need to grab a copy of Hibiki. You can either do so by downloading the zip from GitHub &amp; extracting it or by using git.

`git clone git@github.com:smolespi/Hibiki.git`

Once you've got a copy of Hibiki downloaded &amp; extracted, navigate to it and create a file called `cfg.json` using your editor of choice. 

Copy and paste the contents of `cfg.ex.json` to `cfg.json`, and then you can close `cfg.ex.json`.

You should notice that some values are pre-filled. You should leave these as-is, unless you'd like to change them. An explanation of each value is listed [here][1].

Configure cfg.ex.json to your needs, using the guide linked above. Once you've configured that, all that's left to get basic functionality is to install modules &amp; configure RethinkDB. If you're using Yarn, you can replace npm commands with their respective Yarn varients.

1) Run `npm i` to install any necessary Node modules.
2) Run `rethinkdb` or `rethinkdb.exe` alongside your current terminal.
3) Run `npm run setup` to configure the database for use.
4) Run `node .` to run Hibiki once it's been configured.

That's it! You now have a basic instance of Hibiki running. Invite it, and try to run the ping command.

<!-- docker when? -->
Obviously, this isn't going to work very well for an instance aiming to be up 24/7. For that, it's recommended to use [PM2][2]. You can read their docs to learn how to get that up.

However, this isn't all. If you'd like to take advantage of all of Hibiki's features, you should setup the web dashboard. You can do so using [this guide][3].

Note: As of v3.0.0, server configuration has moved entirely to the web dashboard. This will not last long as a basic configuration command will be shipping in a future update.

[1]: https://github.com/smolespi/Hibiki/wiki/Hosting-Config "Config File"
[2]: https://pm2.keymetrics.io/ "PM2"
[3]: https://github.com/smolespi/Hibiki/wiki/Hosting-Dashboard "Dashboard Configuration"
