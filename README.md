# 🐳 Docker Gyan — Learn Docker the Simple Way

> Learn Docker from scratch with plain-language markdown notes. From "what is Docker" to best practices — perfect for beginners.

[![Docker](https://img.shields.io/badge/Docker-🐳-blue?logo=docker&logoColor=white)](https://www.docker.com/)
[![Notes](https://img.shields.io/badge/Type-Learning%20Notes-green)](https://github.com/)
[![Beginner Friendly](https://img.shields.io/badge/Level-Beginner-orange)](https://github.com/)
[![Markdown](https://img.shields.io/badge/Format-Markdown-yellow)](https://guides.github.com/features/mastering-markdown/)

> A beginner-friendly, **markdown-only** notes repository for learning Docker from scratch.  
> No code files. Just simple explanations, real commands, and clear examples.

---

## 📖 About This Project

**Docker Gyan** is a beginner-friendly learning repository designed to help anyone master Docker from scratch.

### 🎯 Purpose
- Learn Docker concepts in simple, plain language
- Understand containers, images, Dockerfiles, volumes, networking, and Compose
- Get hands-on with real Docker commands — no prior experience needed

### 👯 Who This Is For
- Students and developers new to containerization
- Anyone wanting to learn Docker without installing complex tools
- Learners who prefer markdown notes over video courses

### 📚 What's Inside
9 numbered folders taking you from "what is Docker" to best practices, plus a cheatsheet, glossary, and troubleshooting guide.

### 🛠️ Tech Stack
- **Format:** Markdown (`.md`)
- **License:** MIT
- **No code files** — just notes and examples

---

## 📸 What You'll Find Here

<p align="center">
  <img src="https://docs.docker.com/get-started/images/docker.svg" alt="Docker Logo" width="150"/>
</p>

> 💡 Add your own diagrams or screenshots in an `assets/` folder and link them here.

---

## 🗂️ Repository Structure

| Folder | What's Inside |
|--------|---------------|
| `01-basics/` | What is Docker, containers vs VMs, installation |
| `02-images-and-containers/` | Your first container, Dockerfile, image layers |
| `03-docker-hub/` | Login, push, pull, public vs private repos |
| `04-storage/` | Volumes, bind mounts, data persistence |
| `05-networking/` | Bridge, host, none, container communication |
| `06-docker-compose/` | Multi-container apps, `docker-compose.yml` |
| `07-cheatsheet/` | Most-used Docker commands in one place |
| `08-troubleshooting/` | Common errors and fixes |
| `09-best-practices/` | Small images, non-root user, multi-stage builds |

---

## 🚀 Quick Start

Read the notes in order:

1. 📖 [`01-basics/what-is-docker.md`](01-basics/what-is-docker.md) — Understand what Docker is
2. 🛠️ [`01-basics/install-and-verify.md`](01-basics/install-and-verify.md) — Install Docker and run `hello-world`
3. 📦 [`02-images-and-containers/your-first-container.md`](02-images-and-containers/your-first-container.md) — Run your first container
4. 📝 [`02-images-and-containers/writing-a-dockerfile.md`](02-images-and-containers/writing-a-dockerfile.md) — Write your first Dockerfile

---

## 🐳 Your First Docker Command

```bash
# Run the official hello-world container
docker run hello-world
```

**What happens?**
1. Docker checks if the image exists locally
2. If not, it downloads it from Docker Hub
3. It creates and starts a container from that image
4. You see a friendly message in your terminal

---

## 🧭 Learning Roadmap

```mermaid
flowchart LR
    A[Install Docker] --> B[Run First Container]
    B --> C[Write Dockerfile]
    C --> D[Build & Tag Image]
    D --> E[Push to Docker Hub]
    E --> F[Use Volumes]
    F --> G[Set Up Networking]
    G --> H[Docker Compose]
    H --> I[Best Practices]
```

---

## 📚 Key Concepts (Glossary)

See [`glossary.md`](glossary.md) for simple definitions:

| Term | Simple Meaning |
|------|----------------|
| 🐳 **Image** | A read-only template (like a recipe) |
| 📦 **Container** | A running instance of an image |
| 🏗️ **Dockerfile** | Instructions to build an image |
| 📂 **Volume** | A folder that survives container deletion |
| 🌐 **Network** | How containers talk to each other |
| 🏷️ **Tag** | A version label for an image |

---

## ✅ Prerequisites

- A computer (Windows, macOS, or Linux)
- [Docker Desktop](https://www.docker.com/products/docker-desktop) or [Docker Engine](https://docs.docker.com/engine/)
- Basic comfort with the terminal/command prompt

---

## 🤝 How to Contribute

1. Fork this repo
2. Create a new branch (`git checkout -b improve-docker-notes`)
3. Make your changes (fix typos, add examples, improve explanations)
4. Commit and push (`git push origin improve-docker-notes`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License**. See [`LICENSE`](LICENSE) for details.

---

## 🙌 Acknowledgments

- [Docker Documentation](https://docs.docker.com/)
- [Docker Hub](https://hub.docker.com/)
- The open-source community for awesome Docker images

---

<p align="center">
  <b>Happy learning! 🐳🚀</b>
</p>
