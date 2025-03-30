This example config sets up Nginx as a reverse proxy for FRacker, with SSL enabled via a self-signed or real certificate.

---

## Example Nginx Config

```nginx
server {
    listen 443 ssl;
    server_name your.domain.com;

    ssl_certificate /etc/nginx/certs/fullchain.pem;
    ssl_certificate_key /etc/nginx/certs/privkey.pem;

    location / {
        proxy_pass http://localhost:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

server {
    listen 80;
    server_name your.domain.com;
    return 301 https://$host$request_uri;
}
```

---

## Tips

- Make sure ports 80 and 443 are open.
- Place your SSL certs in a secure location, and adjust paths accordingly.
- For local testing, you can use [[mkcert](https://github.com/FiloSottile/mkcert)](https://github.com/FiloSottile/mkcert) to generate a trusted self-signed cert.

---

## Docker Mount Example

If running Nginx in Docker:

```yaml
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf
      - ./certs:/etc/nginx/certs
    depends_on:
      - web
```