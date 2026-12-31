# 🧱 How Docker Image Layers Work

Docker images are built in **layers**. Each instruction in a Dockerfile creates a new layer.

---

## 📚 What Are Layers?

Think of an image like a **stack of pancakes**:

```
Layer 4: CMD          (top)
Layer 3: COPY . .
Layer 2: RUN npm install
Layer 1: FROM node:18 (bottom)
```

Each layer is **read-only** except the top layer when a container runs.

---

## 💾 Why Layers Matter

| Benefit | Explanation |
|---------|-------------|
| 🚀 **Faster builds** | Docker reuses unchanged layers from cache |
| 📦 **Smaller downloads** | Only changed layers need to be downloaded |
| 🔄 **Sharing** | Multiple images can share the same base layers |

---

## 🔍 Example

```dockerfile
FROM ubuntu:22.04          # Layer 1: Base OS (~78 MB)
RUN apt-get update         # Layer 2: Update package list
RUN apt-get install curl   # Layer 3: Install curl
COPY . /app                # Layer 4: Copy your files
CMD ["echo", "hello"]      # Layer 5: Default command
```

If you change only your files (`COPY`), Docker reuses Layers 1–3 and only rebuilds Layers 4–5.

---

## 🧪 View Image Layers

```bash
# See the history/layers of an image
docker history my-app:latest

# See detailed image info
docker inspect my-app:latest
```

---

## 🧠 Best Practice: Order Matters

Put instructions that change **less often** at the top:

```dockerfile
# GOOD
FROM node:18
COPY package*.json ./     # Changes rarely → cached
RUN npm install           # Changes rarely → cached
COPY . .                  # Changes often → rebuilt each time
CMD ["node", "app.js"]

# BAD
FROM node:18
COPY . .                  # Changes often → busts cache for everything below
RUN npm install           # Rebuilt every time (slow!)
CMD ["node", "app.js"]
```

---

## 📖 Next Step

Read [`03-docker-hub/README.md`](../03-docker-hub/README.md) to learn how to share your images.
