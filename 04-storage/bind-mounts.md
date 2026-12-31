# 🔗 Bind Mounts

A **bind mount** links a folder on your computer directly into a container.  
Changes made in either place show up in the other.

---

## 🎯 Why Use Bind Mounts?

- 💻 **Development:** Edit code on your computer, see changes instantly in the container
- 📄 **Configuration:** Share config files from your computer with the container
- 📊 **Logs:** Write container logs to a folder on your computer

---

## 🛠️ Using a Bind Mount

```bash
# Format: -v /path/on/your/computer:/path/in/container
docker run -d \
  --name my-web \
  -v C:\Users\name\project:/app \
  -p 8080:80 \
  nginx
```

On Mac/Linux:
```bash
docker run -d \
  --name my-web \
  -v /Users/name/project:/app \
  -p 8080:80 \
  nginx
```

---

## 📊 Volume vs Bind Mount

| Feature | Docker Volume | Bind Mount |
|---------|--------------|------------|
| Where data lives | Docker-managed folder | Any folder on your computer |
| Who manages it | Docker | You |
| Best for | Databases, persistent data | Development, config files |
| Easy to back up | ❌ Harder | ✅ Easier |

---

## 💡 Development Example

Run a Node.js app with live code changes:

```bash
docker run -d \
  --name my-node-app \
  -v C:\Users\name\my-app:/app \
  -p 3000:3000 \
  node:18 \
  npm start
```

Now when you edit files on your computer, the container sees the changes immediately.

---

## ⚠️ Tips

- Use **absolute paths** (full paths starting from root)
- On Windows, use forward slashes or escape backslashes: `C:/Users/name/project`
- Bind mounts are great for development, but volumes are better for production databases

---

## 📖 Next Step

Read [`05-networking/README.md`](../05-networking/README.md) to learn how containers talk to each other.
