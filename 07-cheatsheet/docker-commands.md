# 📋 Docker Commands Cheatsheet

The most-used Docker commands, all in one place. Keep this handy!

---

## 🐳 Installation & Info

```bash
docker --version           # Check Docker version
docker info                # Docker system information
docker login               # Login to Docker Hub
docker logout              # Logout from Docker Hub
```

---

## 📦 Images

```bash
docker images              # List all images
docker pull             # Download an image
docker build -t name:tag . # Build an image from Dockerfile
docker rmi               # Remove an image
docker image prune         # Remove unused images
docker tag src dest          # Tag an image
```

---

## 📦 Containers

```bash
docker run                # Create and start a container
docker run -d             # Run in background (detached)
docker run -it            # Interactive terminal
docker run --name name    # Name your container
docker run -p 8080:80     # Publish a port
docker run -v vol:/path   # Mount a volume
docker ps                    # List running containers
docker ps -a                 # List all containers
docker stop <id>             # Stop a container
docker start <id>            # Start a container
docker restart <id>          # Restart a container
docker rm <id>               # Remove a container
docker container prune       # Remove all stopped containers
docker logs <id>             # View container logs
docker exec -it <id> sh      # Open shell inside container
docker inspect <id>          # Detailed container info
```

---

## 🌐 Networks

```bash
docker network ls            # List networks
docker network create name   # Create a network
docker network rm name       # Remove a network
docker network inspect name  # Network details
```

---

## 💾 Volumes

```bash
docker volume ls             # List volumes
docker volume create name    # Create a volume
docker volume rm name        # Remove a volume
docker volume prune          # Remove unused volumes
```

---

## 🎼 Docker Compose

```bash
docker compose up -d         # Start all services (background)
docker compose down          # Stop and remove everything
docker compose ps            # List containers
docker compose logs          # View logs
docker compose logs web      # Logs for one service
docker compose down -v       # Stop and remove volumes too
```

---

## 🧹 Clean Up Everything

```bash
# Stop all containers
docker stop $(docker ps -q)

# Remove all containers
docker rm $(docker ps -a -q)

# Remove all images
docker rmi $(docker images -q)

# Remove all unused data (images, containers, networks, volumes)
docker system prune -a
```

> ⚠️ Warning: These delete data permanently!

---

## 🔍 Quick Reference: Common Flags

| Flag | Meaning |
|------|---------|
| `-d` | Detached mode (run in background) |
| `-it` | Interactive + TTY (terminal) |
| `-p` | Publish port (host:container) |
| `-v` | Volume or bind mount |
| `--name` | Container name |
| `--rm` | Auto-remove container on exit |
| `-e` | Environment variable |
| `--network` | Connect to a network |

---

<p align="center"><b>Bookmark this page! 🔖</b></p>
