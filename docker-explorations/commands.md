# Docker Essential Cheatsheet

A practical guide to the most common Docker commands, moving from basic container management to multi-container environments.

---

## 1. Container Lifecycle Management

These commands help you create, start, stop, and clean up individual containers.

- **Run a container:** Creates and starts a container from an image.
  ```bash
  docker run -d --name my-container -p 8080:80 nginx
  ```
  _(Flags: `-d` runs in the background, `--name` assigns a custom name, `-p` maps host port 8080 to container port 80)_
- **List running containers:** Shows all active containers.
  ```bash
  docker ps
  ```
- **List all containers:** Shows all containers, including stopped ones.
  ```bash
  docker ps -a
  ```
- **Stop a container:** Gracefully stops a running container.
  ```bash
  docker stop my-container
  ```
- **Start a container:** Restarts a previously stopped container.
  ```bash
  docker start my-container
  ```
- **Remove a container:** Deletes a stopped container.
  ```bash
  docker rm my-container
  ```

---

## 2. Image Management

Images are the read-only templates used to create containers.

- **Pull an image:** Downloads an image from Docker Hub without running it.
  ```bash
  docker pull ubuntu:latest
  ```
- **List local images:** Shows all images downloaded or built on your system.
  ```bash
  docker images
  ```
- **Build an image:** Creates a custom image using a local `Dockerfile`.
  ```bash
  docker build -t my-app:1.0 .
  ```
  _(Flag: `-t` tags the image with a name and optional version tag; `.` points to the current directory)_
- **Remove an image:** Deletes a local image (only works if no containers are using it).
  ```bash
  docker rmi ubuntu:latest
  ```

---

## 3. Inspecting & Debugging

Use these commands when you need to figure out what is happening inside a container.

- **View container logs:** Displays the terminal output/logs of a container.
  ```bash
  docker logs -f my-container
  ```
  _(Flag: `-f` streams the logs in real-time)_
- **Execute commands inside:** Opens an interactive terminal shell inside a running container.
  ```bash
  docker exec -it my-container bash
  ```
  _(Flags: `-it` keeps the session interactive and allocates a pseudo-TTY terminal)_
- **Inspect container details:** Returns low-level configuration metadata in JSON format.
  ```bash
  docker inspect my-container
  ```
- **View resource usage:** Displays a live stream of CPU, memory, and network usage.
  ```bash
  docker stats
  ```

---

## 4. Volumes & Networks (Intermediate)

Essential for preserving data (persistence) and letting containers talk to each other.

- **List volumes:** Lists all persistent storage volumes.
  ```bash
  docker volume ls
  ```
- **Create a volume:** Creates a managed storage space outside the container lifecycle.
  ```bash
  docker volume create my-db-data
  ```
- **Mount a volume:** Run a container with data persistence attached.
  ```bash
  docker run -d -v my-db-data:/var/lib/mysql mysql
  ```
- **List networks:** Shows available virtual networks.
  ```bash
  docker network ls
  ```
- **Create a network:** Creates an isolated network so containers can communicate securely.
  ```bash
  docker network create my-app-network
  ```

---

## 5. System Cleanup

Docker can quickly consume disk space with old layers, stopped containers, and unused volumes.

- **Remove unused objects:** Cleans up stopped containers, unused networks, and dangling images.
  ```bash
  docker system prune
  ```
- **Deep system cleanup:** Removes _all_ unused images and volumes as well. **Warning: This deletes persistent data.**
  ```bash
  docker system prune -a --volumes
  ```
