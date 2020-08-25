RethinkDB is fairly straight-forward to get up and running, however, availability differs depending on your OS or Linux distro.

## Installation
Most major Linux distributions are natively supported - you can read how to install them [here][1]. macOS is also natively supported via a DMG installer.

However, if you're running Windows, you'll have to download an [older binary][2] as the latest version of RethinkDB hasn't been compiled properly for it yett.

## Setup
You can configure RethinkDB securely using options, but we won't touch on it in this guide. All we'll need for this is the ability to run it.

Navigate to the Hibiki directory and run `rethinkdb` (or run the `rethinkdb.exe` file on Windows). You should get some output. If it's not anything bad, you can either open another terminal window to run the setup script, or you can use [screen][3] on Linux and detach it using ctrl+a + ctrl+d. 

Once you're in the Hibiki directory and have all node modules installed with RethinkDB running, run the following command to setup the initial database:

`npm run setup`

Doing so will create the core database files and output any errors if needed. Once it exits with a success message, you can move onto configuring the bot.

[➡ Next Page (Config File)][4]

[1]: https://rethinkdb.com/docs/install/ "RethinkDB Install Guide"
[2]: https://download.rethinkdb.com/repository/raw/windows/rethinkdb-2.3.6.zip "RethinkDB v2.3.6"
[3]: https://www.gnu.org/software/screen/ "Screen"
[4]: https://github.com/smolespi/Hibiki/wiki/Config-File "Config File"