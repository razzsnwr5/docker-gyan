# 💾 Volumes

A **volume** is a folder managed by Docker that lives outside the container.  
Data in a volume survives even if you delete the container.

---

## 🎯 Why Use Volumes?

Containers are temporary. If you delete a container, everything inside it is gone.  
Volumes let you save important data like:

- Database files
- User uploads
- Logs
- Configuration files

---

## 🛠️ Volume Commands

| Command | What it does |
|---------|--------------|
| `docker volume create my-vol` | Create a volume |
| `docker volume ls` | List all volumes |
| `docker volume inspect my-vol` | See volume details |
| `docker volume rm my-vol` | Delete a volume |
| `docker volume prune` | Delete all unused volumes |

---

## 🚀 Using a Volume

### 1. Create a volume

```bash
docker volume create my-data
```

### 2. Run a container with the volume

```bash
docker run -d \
  --name my-db \
  -v my-data:/var/lib/mysql \
  mysql:8
```

- `-v my-data:/var/lib/mysql` = mount volume `my-data` to container path `/var/lib/mysql`

### 3. Delete the container — data stays safe

```bash
docker rm -f my-db
```

### 4. Start a new container with the same volume — data is still there!

```bash
docker run -d \
  --name my-new-db \
  -v my-data:/var/lib/mysql \
  mysql:8
```

---

## 🧠 Volume vs Container Storage

| Storage | Survives container deletion? |
|---------|------------------------------|
| Inside container (default) | ❌ No |
| Docker volume | ✅ Yes |

---

## 📖 Next Step

Read [`bind-mounts.md`](bind-mounts.md) to learn another way to share data between your computer and containers.
