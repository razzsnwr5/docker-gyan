# 🌐 Web App + Database Example

A complete example: a web application connected to a PostgreSQL database using Docker Compose.

---

## 📁 Project Structure

```
my-app/
├── docker-compose.yml
├── .env
└── app/
    ├── server.js
    └── package.json
```

---

## 📄 docker-compose.yml

```yaml
version: "3.8"

services:
  web:
    build: ./app
    ports:
      - "3000:3000"
    environment:
      - DB_HOST=db
      - DB_PORT=5432
      - DB_USER=postgres
      - DB_PASSWORD=secretpassword
      - DB_NAME=myapp
    depends_on:
      - db
    networks:
      - app-network

  db:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: secretpassword
      POSTGRES_DB: myapp
    volumes:
      - db-data:/var/lib/postgresql/data
    networks:
      - app-network

networks:
  app-network:
    driver: bridge

volumes:
  db-data:
```

---

## 🔐 .env File

Create a `.env` file for sensitive values:

```text
POSTGRES_PASSWORD=secretpassword
DB_PASSWORD=secretpassword
```

> ⚠️ Never commit `.env` files to git! Add it to `.gitignore`.

---

## 🚀 Run the Example

```bash
# 1. Create the project folder
mkdir my-app && cd my-app

# 2. Create docker-compose.yml (copy from above)

# 3. Create .env file

# 4. Start everything
docker compose up -d

# 5. Check running containers
docker compose ps

# 6. View logs
docker compose logs

# 7. Access the web app
# Open http://localhost:3000 in your browser

# 8. Stop everything
docker compose down
```

---

## 🧠 How It Works

1. `docker compose up -d` reads `docker-compose.yml`
2. It creates the `app-network` bridge network
3. It starts the `db` container (PostgreSQL)
4. It builds and starts the `web` container (your app)
5. The web container connects to the database using hostname `db`
6. Data is saved in the `db-data` volume

---

## 🧹 Clean Up

```bash
# Stop and remove containers
docker compose down

# Also remove the volume (deletes database data!)
docker compose down -v
```

---

## 📖 Next Step

Read [`07-cheatsheet/docker-commands.md`](../07-cheatsheet/docker-commands.md) for a quick command reference.
