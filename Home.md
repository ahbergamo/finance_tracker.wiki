# Home

**FRacker** is a self-hosted personal finance tracker built with Flask and MariaDB, designed to run in Docker and connect to an external database — like a Synology NAS.

It helps you:
- Track income and expenses
- Categorize transactions
- Generate budget reports
- Import bank statements

---

## Features

- Modular Flask architecture
- Dockerized setup
- Devcontainer support for VS Code
- External MariaDB support
- Budget & category tracking
- Dashboard with insights (coming soon)

---

## Quick Start

Check out the [Getting Started](Getting-Started) page for setup instructions.

---

## Documentation Index

- [Getting Started](Getting-Started)
- [External Database Setup](External-Database-Setup)
- [Nginx & SSL Configuration](Nginx-SSL-Configuration)
- [Development Guide](Development-Guide)


# External Database Setup

You can run FRacker with a remote MariaDB server, like one hosted on a Synology NAS or a dedicated DB server.

---

## Docker Environment

Edit your `.env` file or `docker-compose.override.yml` (if using one) to include the external database connection:

```env
DB_HOST=192.168.68.101
DB_PORT=3306
DB_USER=finance_user
DB_PASSWORD=your_secure_password
DB_NAME=finance_tracker
```

Then, in your `config.py`, load these settings using `os.getenv`.

---

## Ensure Remote Access Is Enabled

1. Log into your MariaDB server.
2. Confirm that the user has permission to connect remotely:

   ```sql
   GRANT ALL PRIVILEGES ON finance_tracker.* TO 'finance_user'@'%' IDENTIFIED BY 'your_secure_password';
   FLUSH PRIVILEGES;
   ```

3. Check your firewall/router to ensure port **3306** is open (internally).

---

## Tips

- You can test connectivity using `telnet 192.168.68.101 3306` from your dev machine.
- Ensure MariaDB’s `bind-address` is not restricted to `127.0.0.1`.

---

## Docker Compose Example

If you're running Flask in Docker but using an external DB:

```yaml
services:
  web:
    build: .
    ports:
      - "5000:5000"
    environment:
      DB_HOST: 192.168.68.101
      DB_PORT: 3306
      DB_USER: finance_user
      DB_PASSWORD: your_secure_password
      DB_NAME: finance_tracker
```


# Nginx & SSL Configuration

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