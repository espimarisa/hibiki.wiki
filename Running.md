All that's left is running the bot and optionally configuring the dashboard to use an [nginx][1] proxy.

## Running Hibiki
To start Hibiki in development mode, be sure you have the database open, and then run `npm run dev`. This will run nodemon which will watch for file changes and will automatically restart the app.

To run Hibiki in production mode (permanent hosting), be sure you have the database open, and run `npm start`. This will run Hibiki using pm2, and you can safely close the terminal running Node and it should continue run in the background. You should consider using [screen][2] on Linux to keep the database running.

Do note that you should have pm2 installed globally if you're going to do this, so you can run `pm2 kill` and `pm2 restart`.

`npm i -g pm2`

If you aren't configuring the dashboard for a production environment, you're done!

## Reverse Proxy
If you're running Hibiki in a production environment, it's a good idea to set up an nginx reverse proxy so you don't have to navigate to a port to get to the dashboard. You can find instructions to install nginx on your OS online, but here's an example reverse proxy that works with Hibiki.

```NGINX
server {
  listen 80;
  listen 443 ssl;
  server_name websitename;
  # If you have SSL certs from Cloudflare or Lets Encrypt, uncomment & point to them
  # ssl_certificate ssl/cert.pem;
  # ssl_certificate_key ssl/cert.key;
  location / {
    # Change PORT to the port in config.json
    proxy_pass http://localhost:PORT;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_cache_bypass $http_upgrade;
  }
}
```

[1]: https://www.nginx.com/ "nginx"
[2]: https://www.gnu.org/software/screen/ "screen"
