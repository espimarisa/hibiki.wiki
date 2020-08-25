1) Install Git, Node.js, RethinkDB, and optionally nginx
2) Clone the repository, install node modules using `npm i`
3) Run RethinkDB and `npm run setup` to configure the DB
4) Copy config.example.json to config.json and edit it's [options][1]
5) Run the bot using `npm start` (or `npm run dev` for development mode, be sure you have pm2 installed globally for prod)
6) Optionally setup an [nginx reverse proxy][2] for the dash

[1]: https://github.com/smolespi/Hibiki/wiki/Config-File "Options"
[2]: https://github.com/smolespi/Hibiki/wiki/Running "Reverse Proxy"