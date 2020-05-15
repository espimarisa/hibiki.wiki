Hibiki's web dashboard is the preferred way to configure guilds, however, as of v3.1.0 a configuration command is also included, albeit not as nice.

## Dashboard Setup
Not much will be covered here, but it is fairly straight forward.
1) Be sure your cfg.json is configured properly.
2) Either go to the IP:port directly or configure a reverse proxy to point to a domain.

An example nginx reverse proxy that works with Hibiki:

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
