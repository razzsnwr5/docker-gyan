# 🏆 Docker Best Practices

Tips for writing clean, secure, and efficient Dockerfiles and containers.

---

## 📏 1. Keep Images Small

Smaller images = faster downloads and deployments.

| Tip | Example |
|-----|---------|
| Use slim base images | `python:3.9-slim` instead of `python:3.9` |
| Use Alpine Linux | `node:18-alpine` instead of `node:18` |
| Remove unnecessary files | Clean up in the same `RUN` layer |
| Use multi-stage builds | See tip #6 |

**Bad:**
```dockerfile
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y curl
RUN apt-get clean
```

**Good:**
```dockerfile
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y curl && rm -rf /var/lib/apt/lists/*
```

---

## 🔒 2. Don't Run as Root

Running as root inside a container is a security risk.

```dockerfile
FROM node:18

# Create a non-root user
RUN useradd -m myuser

# Switch to that user
USER myuser

CMD ["node", "app.js"]
```

---

## 🔐 3. Never Store Secrets in Images

Never put passwords, API keys, or tokens in your Dockerfile or image.

**Bad:**
```dockerfile
ENV DB_PASSWORD=mysecret123   # Don't do this!
```

**Good:**
```dockerfile
ENV DB_PASSWORD
# Pass the value at runtime:
docker run -e DB_PASSWORD=mysecret123 my-image
# Or use a .env file with docker compose
```

---

## 🧹 4. Use .dockerignore

Exclude files you don't need in your image.

```text
node_modules
.git
.gitignore
README.md
npm-debug.log
.DS_Store
```

This makes builds faster and images smaller.

---

## 🏗️ 5. Order Matters for Cache

Put instructions that change rarely at the top of your Dockerfile.

**Good:**
```dockerfile
FROM node:18
WORKDIR /app
COPY package*.json ./
RUN npm install          # Changes rarely → cached
COPY . .                 # Changes often → rebuilt
CMD ["node", "app.js"]
```

---

## ⚡ 6. Use Multi-Stage Builds

Build your app in one stage, copy only the result to the final image.

```dockerfile
# Stage 1: Build
FROM node:18 AS builder
WORKDIR /app
COPY . .
RUN npm install && npm run build

# Stage 2: Run (smaller image)
FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
CMD ["node", "dist/server.js"]
```

---

## 📝 7. One Process Per Container

Each container should do one thing.

| Good | Bad |
|------|-----|
| One container for web app | Web app + database in one container |
| One container for database | Web app + database + cache in one container |

Use Docker Compose to run multiple containers together.

---

## 🏷️ 8. Use Specific Tags

Avoid `latest` in production.

```dockerfile
# Bad - you don't know which version you're getting
FROM nginx:latest

# Good - exact version
FROM nginx:1.25
```

---

## 🧪 9. Use Health Checks

Tell Docker how to check if your app is healthy.

```dockerfile
HEALTHCHECK --interval=30s --timeout=10s \
  CMD curl -f http://localhost:3000/health || exit 1
```

---

## 📖 Summary Checklist

- [ ] Image is as small as possible
- [ ] Container doesn't run as root
- [ ] No secrets in Dockerfile
- [ ] `.dockerignore` is used
- [ ] Layers are ordered for caching
- [ ] Specific tags (not `latest`)
- [ ] One process per container
- [ ] Multi-stage builds for compiled apps

---

<p align="center"><b>Follow these practices and you'll write great Dockerfiles! 🎯</b></p>
