gonic supports a `proxy-prefix` config file option, env var, or command line argument

for example with `GONIC_PROXY_PREFIX=gonic`

# nginx
```nginx
  location /gonic/ {
      proxy_pass http://localhost:4747/;
      # set "Secure" cookie if using HTTPS
      proxy_cookie_path / "/; Secure";
      # set "X-Forwarded-Host" header for last.fm connection callback
      proxy_set_header X-Forwarded-Host $host;
  }
```

# traefik
coming soon

# caddy
coming soon