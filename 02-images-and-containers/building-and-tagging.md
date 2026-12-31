# 🏗️ Building and Tagging Images

Learn how to build Docker images and give them meaningful names and versions.

---

## 🏗️ Build an Image

```bash
# Basic build
docker build -t my-app .

# Build with a specific Dockerfile
docker build -t my-app -f Dockerfile.prod .

# Build without using cache
docker build --no-cache -t my-app .
```

- `-t` = tag (name for your image)
- `.` = current directory (where the Dockerfile is)

---

## 🏷️ Tag an Image

Tags help you version your images.

```bash
# Tag an existing image
docker tag my-app:latest my-app:v1.0

# Tag with a username (for Docker Hub)
docker tag my-app:latest john Doe/my-app:v1.0
```

**Tag format:** `repository:tag`  
If you don't specify a tag, Docker uses `latest`.

---

## 📦 Real Example

```bash
# 1. Build the image
docker build -t my-web-app .

# 2. Tag it with a version
docker tag my-web-app:latest my-web-app:v1.0

# 3. Tag it for Docker Hub (replace 'yourname' with your Docker Hub ID)
docker tag my-web-app:latest yourname/my-web-app:v1.0

# 4. See all your images
docker images
```

---

## 📂 View Images

```bash
# List all images
docker images

# Remove an image
docker rmi my-web-app:v1.0

# Remove all unused images
docker image prune
```

---

## 🧠 Why Tagging Matters

| Without Tags | With Tags |
|--------------|-----------|
| `my-app:latest` — which version is this? | `my-app:v1.0`, `my-app:v1.1`, `my-app:v2.0` |
| Hard to roll back | Easy to switch to a previous version |
| Confusing in teams | Clear for everyone |

---

## 📖 Next Step

Read [`03-docker-hub/login-push-pull.md`](../03-docker-hub/login-push-pull.md) to learn how to share your images on Docker Hub.
