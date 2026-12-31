# 🔧 Common Errors and Fixes

Don't panic when something goes wrong! Here are the most common Docker problems and how to fix them.

---

## ❌ 1. "docker" command not found

**Problem:** Your terminal doesn't recognize the `docker` command.

**Fix:**
- Restart your terminal after installing Docker
- On Windows: Make sure Docker Desktop is running
- On Linux: Add your user to the docker group:
  ```bash
  sudo usermod -aG docker $USER
  ```
  Then log out and log back in.

---

## ❌ 2. "Cannot connect to the Docker daemon"

**Problem:** Docker Engine isn't running.

**Fix:**
- **Windows/Mac:** Start Docker Desktop
- **Linux:** Start the Docker service:
  ```bash
  sudo systemctl start docker
  ```

---

## ❌ 3. "Port is already allocated"

**Problem:** Another program is using the port you want (e.g., port 80 or 8080).

**Fix:**
- Use a different port:
  ```bash
  docker run -p 8081:80 nginx   # Use 8081 instead of 8080
  ```
- Or stop the program using that port

---

## ❌ 4. Container exits immediately

**Problem:** The container starts and stops right away.

**Fix:**
- The main command finished and there's nothing keeping it alive
- Run with `-it` to see what's happening:
  ```bash
  docker run -it my-image sh
  ```
- Check the logs:
  ```bash
  docker logs <container-id>
  ```

---

## ❌ 5. "Permission denied" (Linux)

**Problem:** You need `sudo` for every Docker command.

**Fix:**
```bash
sudo usermod -aG docker $USER
# Then log out and log back in
```

---

## ❌ 6. Image pull fails / Network error

**Problem:** Can't download images from Docker Hub.

**Fix:**
- Check your internet connection
- Try again later (Docker Hub might be down)
- Use a mirror or VPN if needed

---

## ❌ 7. "No such container"

**Problem:** You're using a wrong container ID or name.

**Fix:**
- List containers to get the correct ID:
  ```bash
  docker ps -a
  ```
- Container IDs can be shortened (first few characters are enough)

---

## ❌ 8. Volume data not persisting

**Problem:** Data disappears when container is deleted.

**Fix:**
- Make sure you're using a **named volume** or **bind mount**, not just storing inside the container:
  ```bash
  docker run -v my-data:/path/in/container  ...   # Named volume ✅
  docker run -v /host/path:/path/in/container ... # Bind mount ✅
  ```

---

## ❌ 9. Docker Desktop won't start (Windows)

**Problem:** Docker Desktop fails to launch.

**Fix:**
- Enable WSL 2 feature in Windows
- Restart your computer
- Check virtualization is enabled in BIOS

---

## ❌ 10. Out of disk space

**Problem:** Docker images and containers take up too much space.

**Fix:**
```bash
docker system prune -a    # Remove all unused data
docker volume prune       # Remove unused volumes
```

---

## 🩺 Debugging Checklist

When something isn't working, check in this order:

1. Is Docker running? (`docker info`)
2. Is the image downloaded? (`docker images`)
3. Is the container running? (`docker ps -a`)
4. What do the logs say? (`docker logs <name>`)
5. Is the port available? (`docker ps` to check port mappings)
6. Are environment variables set correctly?

---

## 📖 Next Step

Read [`09-best-practices/tips.md`](../09-best-practices/tips.md) to learn how to write better Dockerfiles.
