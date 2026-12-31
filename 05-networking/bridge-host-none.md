# 🌉 Bridge, Host, and None Networks

Docker has different network types that control how containers connect.

---

## 🌉 Bridge Network (Default)

Each container gets its own internal IP address. Containers on the same bridge network can talk to each other using container names.

```
Your Computer
    ↓
Docker Bridge Network (docker0)
    ↓
Container 1 (172.17.0.2) ──── Container 2 (172.17.0.3)
```

**Use bridge when:** You want containers to talk to each other but stay isolated from your computer's network.

---

## 🏠 Host Network

The container uses your computer's network directly. No isolation.

```
Your Computer (port 80) ←── Container (port 80)
```

**Use host when:** You need maximum network performance and don't need isolation.

```bash
docker run --network host nginx
```

---

## 🚫 None Network

The container has no network at all. It's completely isolated.

```
Container ───╳ (no network)
```

**Use none when:** You run a container that doesn't need internet or network access.

```bash
docker run --network none busybox
```

---

## 📊 Comparison

| Network | Container can access internet? | Other containers can find it? | Your computer can access it? |
|---------|-------------------------------|-------------------------------|------------------------------|
| Bridge | ✅ Yes (via NAT) | ✅ Yes (by container name) | ✅ Yes (if ports are published) |
| Host | ✅ Yes | ✅ Yes | ✅ Yes (directly) |
| None | ❌ No | ❌ No | ❌ No |

---

## 🛠️ Commands

```bash
# List networks
docker network ls

# Inspect a network
docker network inspect bridge

# Create a custom bridge network
docker network create my-network

# Run a container on a specific network
docker run --network my-network --name my-container nginx

# Remove a network
docker network rm my-network
```

---

## 📖 Next Step

Read [`container-to-container.md`](container-to-container.md) to see how containers talk to each other in practice.
