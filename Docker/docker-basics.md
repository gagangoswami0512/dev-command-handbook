
# Docker Basics

## 1. Pull an Image

```bash
docker pull python:3.15-slim-trixie
```

**Explanation:**

Downloads a Docker image from Docker Hub.

**Use case:**

When you need a preconfigured Python environment.

---

## 2. List Images

```bash
docker images
```

**Explanation:**

Displays all locally available Docker images.

---

## 3. Build an Image

```bash
docker build -t my-app .
```

**Explanation:**

Builds an image using the Dockerfile in the current directory.

---

## 4. Run a Container

```bash
docker run -it --rm python:3.15-slim-trixie
```

**Explanation:**

Creates and starts an interactive container.

`--rm` automatically removes the container after it exits.
