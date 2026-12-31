# 📄 Docker Compose Basics

**Docker Compose** is a tool for defining and running multi-container Docker applications.  
You write a `docker-compose.yml` file, then start everything with one command.

---

## 📋 What is docker-compose.yml?

It's a YAML file that describes:
- Which images to use
- Which ports to publish
- Which volumes to mount
- Which networks to connect
- Environment variables

---

## 📝 Simple Example

```yaml
version: "3.8"

services:
  web:
    image: nginx:latest
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html

  db:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: secretpassword
    volumes:
      - db-data:/var/lib/postgresql/data

volumes:
  db-data:
```

---

## 🔑 Key Sections

| Section | What it does |
|---------|--------------|
| `services` | The containers you want to run |
| `image` | The Docker image to use |
| `ports` | Map host port to container port |
| `volumes` | Persistent data storage |
| `environment` | Environment variables |
| `networks` | Connect services together |

---

## 🚀 Compose Commands

| Command | What it does |
|---------|--------------|
| `docker compose up -d` | Start all services in background |
| `docker compose down` | Stop and remove all services |
| `docker compose ps` | List running containers |
| `docker compose logs` | View logs from all services |
| `docker compose logs <service>` | View logs for one service |
| `docker compose start` | Start stopped services |
| `docker compose stop` | Stop running services |

---

## 🛠️ Hands-On

```bash
# 1. Create a folder and docker-compose.yml
mkdir my-app
cd my-app

# 2. Start everything
docker compose up -d

# 3. Check it's running
docker compose ps

# 4. View logs
docker compose logs

# 5. Stop everything
docker compose down
```

---

## 💡 Tips

- Always specify a version (e.g., `version: "3.8"`)
- Use service names as hostnames for container-to-container communication
- Use `.env` files for sensitive values like passwords
- Run `docker compose down -v` to also delete volumes

---

## 📖 Next Step

Read [`web-and-database-example.md`](web-and-database-example.md) for a complete real-world example.
