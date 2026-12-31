# 🛠️ Install Docker and Verify

Let's get Docker running on your machine and test it with the classic `hello-world` container.

---

## 📥 Step 1: Install Docker

### Windows & Mac

Download and install **Docker Desktop**:

1. Go to: https://www.docker.com/products/docker-desktop/
2. Download the installer for your OS
3. Run the installer and follow the prompts
4. Start Docker Desktop after installation

### Linux

Install **Docker Engine**:

```bash
# Ubuntu/Debian example
sudo apt update
sudo apt install docker.io
sudo systemctl start docker
sudo systemctl enable docker
```

> 💡 On Linux, you may need to add your user to the `docker` group to run Docker without `sudo`:
> ```bash
> sudo usermod -aG docker $USER
> ```
> Then log out and log back in.

---

## ✅ Step 2: Verify Installation

Open your terminal (Command Prompt, PowerShell, or Terminal) and run:

```bash
docker --version
```

You should see something like:
```
Docker version 24.0.0, build xxxxx
```

---

## 🐳 Step 3: Run Your First Container

Run the official `hello-world` image:

```bash
docker run hello-world
```

**What you should see:**

```text
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
...downloading...

Hello from Docker!
This message shows that your installation appears to be working correctly.
...
```

---

## 🔍 What Just Happened?

1. Docker looked for `hello-world` on your computer — not found
2. Docker downloaded it from Docker Hub
3. Docker created and started a container from that image
4. The container printed a message and stopped

---

## 🧪 More Verification Commands

```bash
# Check Docker is running
docker info

# List running containers
docker ps

# List all containers (including stopped ones)
docker ps -a

# List downloaded images
docker images
```

---

## 🛑 Common Issues

| Problem | Fix |
|---------|-----|
| `docker` command not found | Restart your terminal after installation |
| Permission denied (Linux) | Add your user to the `docker` group |
| Docker Desktop won't start | Enable WSL 2 on Windows (WSL 2 backend) |

---

## 📖 Next Step

Read [`02-images-and-containers/your-first-container.md`](../02-images-and-containers/your-first-container.md) to run more containers and learn basic commands.
