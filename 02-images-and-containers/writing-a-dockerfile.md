# 📝 Writing a Dockerfile

A **Dockerfile** is a text file with instructions to build a Docker image.  
Each instruction creates a layer in the image.

---

## 📋 Common Dockerfile Instructions

| Instruction | What it does |
|-------------|--------------|
| `FROM` | Base image to start from |
| `RUN` | Run a command during build |
| `COPY` | Copy files from your computer into the image |
| `CMD` | Command to run when container starts |
| `WORKDIR` | Set the working directory inside the container |
| `EXPOSE` | Document which port the container uses |
| `ENV` | Set environment variables |

---

## 📝 Example: Simple Node.js App

Create a file named `Dockerfile` (no extension):

```dockerfile
# 1. Start from an official Node.js image
FROM node:18

# 2. Set the working directory inside the container
WORKDIR /app

# 3. Copy package files and install dependencies
COPY package*.json ./
RUN npm install

# 4. Copy the rest of your app code
COPY . .

# 5. Tell Docker what port the app uses
EXPOSE 3000

# 6. Command to start the app
CMD ["node", "server.js"]
```

---

## 📝 Example: Simple Python App

```dockerfile
FROM python:3.9

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

CMD ["python", "app.py"]
```

---

## 🧠 Key Concepts

### ORDER MATTERS

Docker caches layers. Put things that change **less often** at the top:

```dockerfile
# GOOD: Dependencies rarely change, so they're cached
COPY package*.json ./
RUN npm install
COPY . .                      # Your code changes often

# BAD: Your code changes every time, busting the cache for everything below
COPY . .
RUN npm install
```

### .dockerignore

Create a `.dockerignore` file to exclude files from being copied:

```text
node_modules
npm-debug.log
.git
.gitignore
README.md
```

This keeps your image smaller and builds faster.

---

## 🛠️ Build Your Image

```bash
# Build with a tag (name:version)
docker build -t my-app:1.0 .

# The dot (.) means the Dockerfile is in the current folder
```

---

## 📖 Next Step

Read [`building-and-tagging.md`](building-and-tagging.md) to learn more about building and tagging images.
