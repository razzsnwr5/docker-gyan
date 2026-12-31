# 📚 Docker Glossary

Simple definitions for common Docker terms. No jargon — just plain language.

---

## 🐳 Image

An **image** is a read-only template used to create containers.  
Think of it like a **recipe** or a **blueprint**. It contains everything needed to run an application: code, libraries, settings, and dependencies.

> Example: An image might contain Node.js, your app code, and all npm packages.

---

## 📦 Container

A **container** is a running instance of an image.  
If the image is the recipe, the container is the **meal cooked from that recipe**. You can run many containers from the same image.

> Example: Start three containers from one `nginx` image to run three web servers.

---

## 🏗️ Dockerfile

A **Dockerfile** is a text file with instructions to build a Docker image.  
It tells Docker: "Start with this base image, install these tools, copy these files, and run this command."

---

## 🏷️ Tag

A **tag** is a version label for an image.  
It helps you identify which version of an image you are using.

> Example: `nginx:latest`, `nginx:1.25`, `ubuntu:22.04`

If you don't specify a tag, Docker uses `latest` by default.

---

## 📂 Volume

A **volume** is a folder stored outside the container that persists even if the container is deleted.  
Use it to save data like databases, uploads, or logs.

---

## 🔗 Bind Mount

A **bind mount** links a folder on your computer directly into a container.  
Changes made in the container show up on your computer, and vice versa.

---

## 🌐 Network

A Docker **network** lets containers talk to each other.  
By default, Docker creates a `bridge` network that containers use to communicate.

---

## 🏠 Registry

A **registry** is a place where Docker images are stored and shared.  
The most popular public registry is **Docker Hub**.

---

## 🏗️ Layer

Images are built in **layers**. Each instruction in a Dockerfile creates a new layer.  
Docker caches layers, so if nothing changed, it reuses them — making builds faster.

---

## 🔌 Port

A **port** is how a container communicates with the outside world.  
You map a container port to a port on your computer (e.g., container port 80 → computer port 8080).

---

## 🧾 Manifest

A manifest is a JSON file that describes an image, including its layers and configuration.

---

## 📦 Repository

A **repository** (or "repo") is a collection of related images with different tags.  
Example: The `nginx` repository on Docker Hub contains many versions of the Nginx image.

---

<p align="center">
  <b>Keep this glossary handy as you read the other notes! 📖</b>
</p>
