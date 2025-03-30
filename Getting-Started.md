This guide helps you run FRacker using Docker and connect to an external MariaDB database.

---

## Prerequisites

- [[Docker](https://www.docker.com/products/docker-desktop/)](https://www.docker.com/products/docker-desktop/) installed
- External MariaDB server ready (see [External Database Setup](External-Database-Setup))

---

## 1. Clone the Repository

```bash
git clone https://github.com/ahbergamo/finance_tracker.git
cd finance_tracker
```

---

## 2. Configure Your Environment

Create a `.env` file and set the database connection values:

```env
DB_HOST=192.168.68.101
DB_PORT=3306
DB_USER=finance_user
DB_PASSWORD=your_secure_password
DB_NAME=finance_tracker
```

Alternatively, add these to your `docker-compose.override.yml` file.

---

## 3. Build and Start the App

```bash
docker compose up --build
```

FRacker should now be running at: [http://localhost:5000/](http://localhost:5000)

---

## 4. Using the App

- Log in or register a new account (initial setup may include default admin creation in future versions)
- Start importing transactions and categorizing data

---

## 5. Next Steps

- [Set up SSL with Nginx](Nginx-SSL-Configuration)
- [Run with a production-ready MariaDB server](External-Database-Setup)
- [Contribute to development](Development-Guide)