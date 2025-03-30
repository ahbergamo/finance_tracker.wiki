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

