Assuming that you've gotten everything that you [need][1] you can go ahead and start setting up the bot.

## Cloning
In order to run Hibiki and keep her updated, it's recommended that you clone the repository using git instead of downloading it from the GitHub website. To do so, you should run the following command in your terminal (Command Prompt, Terminal.app, bash, etc).

`git clone https://github.com/smolespi/Hibiki.git`

Doing so will clone the bot's source and the required git files for future updates. Navigate to the directory using `cd Hibiki` and you can start installing Node modules.

## Node modules
Once you have Node.js installed, you can check to see if it's working (and in your PATH in Windows) by running `node -v`. If it returns the Node.js version, you can contiune. If it doesn't, [Google][2] your issue.

You can opt to install all node modules - this will mean you need node-gyp setup properly (you'll need proper compilers such as make/gcc/cmake, Google around), or you can install only what the bot needs (recommended):

Install all: `npm i`
<br>
**Install recommended**: `npm i --no-optional`

If you're going to be running Hibiki permanently or semi-permanently in a production environment, you might need to install pm2 globally. 

`npm i -g pm2`. 

This will let you restart the bot with `pm2 restart` or kill it with `pm2 kill`.

Once you've got node modules installed, you can move onto setting up the database.

[➡ Next Page (RethinkDB)][3]

[1]: https://github.com/smolespi/Hibiki/wiki "Home"
[2]: https://google.com "Google"
[3]: https://github.com/smolespi/Hibiki/wiki/RethinkDB "RethinkDB"