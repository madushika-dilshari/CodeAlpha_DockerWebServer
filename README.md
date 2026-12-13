# 🐳 Dockerized Static Web Server (Nginx)

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Docker Build and Test](https://github.com/madushika-dilshari/CodeAlpha_DockerWebServer/actions/workflows/docker-build.yml/badge.svg)

A simple static web page served by **Nginx** inside a **Docker** container.
Built as **Task 4** of the **CodeAlpha DevOps Internship**.

## 📸 Preview

![Preview](screenshot.png)

## 📁 Project Structure

```
.
├── Dockerfile      # Image definition (Nginx base image + static page)
├── index.html      # The static web page
└── README.md
```

## 🛠️ What I Did

- Wrote a `Dockerfile` that uses the official **Nginx** image as the base
- Copied the HTML page into Nginx's web root inside the image
- Exposed port **80** and mapped it to port **8080** on the host
- Built the image, ran it as a container, and managed its lifecycle

## 📋 Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed and running

## 🚀 Run Locally

**1. Clone the repository**

```bash
git clone https://github.com/madushika-dilshari/CodeAlpha_DockerWebServer.git
cd CodeAlpha_DockerWebServer
```

**2. Build the image**

```bash
docker build -t codealpha-web-server .
```

**3. Run the container**

```bash
docker run -d -p 8080:80 --name my-web-container codealpha-web-server
```

**4. Open in the browser:** [http://localhost:8080](http://localhost:8080)

## 🧹 Stop and Clean Up

```bash
docker stop my-web-container
docker rm my-web-container
docker rmi codealpha-web-server
```

## 📚 Docker Commands Practiced

| Command | Purpose |
|---|---|
| `docker build` | Build an image from the Dockerfile |
| `docker run -d -p` | Run a container in the background with port mapping |
| `docker ps` | List running containers |
| `docker logs` | View container logs |
| `docker stop` / `docker start` | Control the container lifecycle |

## 🔮 Future Improvements

- [ ] Add a **GitHub Actions** workflow to build the image on every push
- [ ] Push the image to **Docker Hub**
- [ ] Add a custom `nginx.conf`
- [ ] Use a **multi-stage build** for a smaller image
