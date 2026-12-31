# 🔐 Login, Push, and Pull

Docker Hub is like GitHub but for Docker images. You can store your images there and share them with others.

---

## 🔑 Step 1: Create a Docker Hub Account

1. Go to https://hub.docker.com/
2. Sign up for a free account
3. Remember your username and password

---

## 🔐 Step 2: Login

```bash
docker login
```

Enter your Docker Hub username and password when prompted.

> ✅ You should see: `Login Succeeded`

---

## 📤 Step 3: Push an Image

Before pushing, tag your image with your Docker Hub username:

```bash
# Tag your image
docker tag my-app:latest yourusername/my-app:latest

# Push to Docker Hub
docker push yourusername/my-app:latest
```

---

## 📥 Step 4: Pull an Image

Download an image from Docker Hub:

```bash
# Pull an official image
docker pull nginx

# Pull your own image
docker pull yourusername/my-app:latest
```

---

## 🔄 Full Workflow Example

```bash
# 1. Login
docker login

# 2. Build your image
docker build -t my-web-app .

# 3. Tag it with your Docker Hub username
docker tag my-web-app:latest yourusername/my-web-app:v1.0

# 4. Push to Docker Hub
docker push yourusername/my-web-app:v1.0

# 5. On another computer, pull and run it
docker pull yourusername/my-web-app:v1.0
docker run -d -p 8080:80 yourusername/my-web-app:v1.0
```

---

## 🧹 Manage Your Images on Docker Hub

- Log in to https://hub.docker.com/
- You can see all your repositories
- Delete images you no longer need
- Set repositories to public or private

---

## 📖 Next Step

Read [`public-vs-private-repos.md`](public-vs-private-repos.md) to understand repository visibility.
