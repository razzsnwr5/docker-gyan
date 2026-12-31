# 📦 Your First Container

Now that Docker is installed, let's run containers and learn the essential commands.

---

## 🚀 Run a Container

```bash
# Run an Nginx web server container
docker run nginx
```

This downloads the `nginx` image and starts a container from it.  
Press `Ctrl+C` to stop it.

---

## 🔑 Essential Docker Commands

| Command | What it does |
|---------|--------------|
| `docker run <image>` | Create and start a container |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers (including stopped) |
| `docker stop <id>` | Stop a running container |
| `docker start <id>` | Start a stopped container |
| `docker rm <id>` | Delete a container |
| `docker images` | List downloaded images |
| `docker rmi <image>` | Delete an image |

---

## 🧪 Hands-On Examples

### 1. Run Nginx in the background

```bash
docker run -d nginx
```

- `-d` = detached mode (runs in background)

### 2. Give your container a name

```bash
docker run --name my-nginx -d nginx
```

### 3. Map a port to your computer

```bash
docker run -d -p 8080:80 --name my-web nginx
```

- `-p 8080:80` = map host port 8080 to container port 80
- Visit `http://localhost:8080` in your browser

### 4. See container logs

```bash
docker logs my-web
```

### 5. Stop and remove

```bash
docker stop my-web
docker rm my-web
```

---

## 🧹 Clean Up Everything

```bash
# Stop all running containers
docker stop $(docker ps -q)

# Remove all stopped containers
docker container prune

# Remove all unused images
docker image prune
```

> ⚠️ Be careful with `prune` — it deletes things permanently!

---

## 📖 Next Step

Read [`writing-a-dockerfile.md`](writing-a-dockerfile.md) to create your own Docker image.
