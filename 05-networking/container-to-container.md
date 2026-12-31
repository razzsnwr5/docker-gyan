# 🗣️ Container-to-Container Communication

Learn how containers talk to each other using Docker networks.

---

## 🎯 The Problem

By default, containers are isolated. If you have a web app and a database, they need to talk to each other.

---

## ✅ Solution: Custom Bridge Network

### Step 1: Create a network

```bash
docker network create app-network
```

### Step 2: Run a database container on the network

```bash
docker run -d \
  --name my-db \
  --network app-network \
  -e MYSQL_ROOT_PASSWORD=secret \
  mysql:8
```

### Step 3: Run a web app container on the same network

```bash
docker run -d \
  --name my-web \
  --network app-network \
  -p 8080:80 \
  my-web-app
```

### Step 4: Containers talk by name

Inside `my-web`, connect to the database using the container name:

```
Host: my-db
Port: 3306
```

Docker's DNS resolves `my-db` to the correct IP address automatically!

---

## 📝 Complete Example

```bash
# 1. Create network
docker network create my-app-net

# 2. Start database
docker run -d \
  --name db \
  --network my-app-net \
  -e POSTGRES_PASSWORD=mysecretpassword \
  postgres:15

# 3. Start app (connects to db using hostname "db")
docker run -d \
  --name app \
  --network my-app-net \
  -e DB_HOST=db \
  -e DB_PORT=5432 \
  -p 3000:3000 \
  my-app:latest

# 4. Test it
curl http://localhost:3000
```

---

## 🧠 Key Points

| Concept | Explanation |
|---------|-------------|
| Container name as hostname | Use `my-db` instead of an IP address |
| Custom network | Containers on the same network can find each other by name |
| Port publishing | Use `-p` only for ports you want to access from your computer |
| Internal communication | Containers talk directly on the network without publishing ports |

---

## 🧹 Clean Up

```bash
docker stop db app
docker rm db app
docker network rm my-app-net
```

---

## 📖 Next Step

Read [`06-docker-compose/README.md`](../06-docker-compose/README.md) to learn how to run multi-container apps with a single file.
