In order to configure guilds, you'll need the web dashboard setup at the moment. Doing so is fairly easy, albeit, can be time consuming. This won't be covered in-depth as there's plenty of information on how to get an Express webserver pointing to whatever you need to.

1) Be sure your cfg.json is configured properly.
2) Either go to the IP:port directly or configure a reverse proxy.

An example ngingx reverse proxy that works with Hibiki:

```NGINX
server {
  listen 80;
  listen 443 ssl;
  server_name websitename;
  # If you have SSL certs, uncomment & point to them
  # ssl_certificate ssl/cert.pem;
  # ssl_certificate_key ssl/cert.key;
  location / {
    # Change PORT to the port in cfg.json
    proxy_pass http://localhost:PORT;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_cache_bypass $http_upgrade;
  }
}
```

This will be updated with much more explanation soon.

