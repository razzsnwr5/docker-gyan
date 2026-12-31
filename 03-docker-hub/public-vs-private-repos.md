# 🔒 Public vs Private Repositories

On Docker Hub, you can choose who can see and download your images.

---

## 🌍 Public Repository

Anyone on the internet can:
- ✅ See your image
- ✅ Pull (download) your image
- ❌ Push (upload) changes unless you give them access

**Use public repos for:**
- Open source projects
- Images you want to share with the world
- Learning and practice

---

## 🔐 Private Repository

Only you (and people you invite) can:
- ✅ See your image
- ✅ Pull your image
- ✅ Push changes (if you give them access)

**Use private repos for:**
- Company applications
- Images with sensitive code or data
- Personal projects you don't want to share

---

## 📊 Comparison

| Feature | Public | Private |
|---------|--------|---------|
| Who can pull | Anyone | Only you + invited users |
| Who can push | Only you (owner) | Only you + invited users |
| Visible on Docker Hub | Yes | No |
| Free plan limit | Unlimited | Limited (check Docker Hub pricing) |

---

## 🛠️ Change Repository Visibility

1. Go to https://hub.docker.com/
2. Go to your repository
3. Click **Settings**
4. Change visibility to Public or Private
5. Save changes

---

## 💡 Recommendation

| Scenario | Choose |
|----------|--------|
| Learning Docker | Public (free, unlimited) |
| Side project you want to share | Public |
| Work / company app | Private |
| App with API keys or secrets | **Never** put secrets in images — use environment variables instead |

---

⚠️ **Security Warning:** Never store passwords, API keys, or secrets in your Docker image or Dockerfile. Use environment variables or Docker secrets instead.

---

## 📖 Next Step

Read [`04-storage/README.md`](../04-storage/README.md) to learn how to save data permanently with volumes.
