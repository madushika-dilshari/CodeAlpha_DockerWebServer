# 🐳 Dockerized Static Web Server (Nginx)

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![Docker Build, Test and Push](https://github.com/madushika-dilshari/CodeAlpha_DockerWebServer/actions/workflows/docker-build.yml/badge.svg)
[![Docker Hub](https://img.shields.io/badge/Docker_Hub-image-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/madushikadilshari/codealpha-web-server)

A simple static web page served by **Nginx** inside a **Docker** container.
Built as **Task 4** of the **CodeAlpha DevOps Internship**, and extended with a **GitHub Actions** CI/CD pipeline that automatically builds, tests, and publishes the image to **Docker Hub**.

## 📸 Preview

<img src="screenshot.png" alt="Preview of the web page served from the Docker container" width="600">

## 📁 Project Structure

```
.
├── .github/
│   └── workflows/
│       └── docker-build.yml   # CI/CD pipeline (build, test, push to Docker Hub)
├── Dockerfile                 # Image definition (Nginx base image + static page)
├── index.html                 # The static web page
├── screenshot.png             # Preview image used in this README
└── README.md
```

## 🛠️ What I Did

- Wrote a `Dockerfile` that uses the official **Nginx** image as the base
- Copied the HTML page into Nginx's web root inside the image
- Exposed port **80** and mapped it to port **8080** on the host
- Built the image, ran it as a container, and managed its lifecycle
- Set up a **GitHub Actions** workflow that builds the image, tests the running container, and pushes the image to **Docker Hub** on every push to `main`

## 📋 Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed and running

## 🚀 Run Locally

### Option 1: Pull the ready-made image from Docker Hub

```bash
docker pull madushikadilshari/codealpha-web-server:latest
docker run -d -p 8080:80 --name my-web-container madushikadilshari/codealpha-web-server:latest
```

### Option 2: Build the image yourself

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

**Then open in the browser:** [http://localhost:8080](http://localhost:8080)

## ⚙️ CI/CD Pipeline

The workflow in `.github/workflows/docker-build.yml` has two jobs:

**1. `build-and-test`** (runs on every push and pull request to `main`)
1. Checkout the repository
2. Build the Docker image
3. Run the image as a container
4. Test that the web server responds (`curl --fail http://localhost:8080`)
5. Show logs and clean up the container

**2. `push-to-dockerhub`** (runs only on pushes to `main`, after the tests pass)
1. Log in to Docker Hub using repository secrets
2. Build and push the image to Docker Hub

Docker Hub credentials are stored as encrypted **GitHub Secrets** (`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`), never in the code. If any step fails, the badge at the top of this README turns red.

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
| `docker pull` | Download an image from Docker Hub |
| `docker ps` | List running containers |
| `docker logs` | View container logs |
| `docker stop` / `docker start` | Control the container lifecycle |

## 🔮 Future Improvements

- [x] Add a **GitHub Actions** workflow to build the image on every push
- [x] Push the image to **Docker Hub**
- [ ] Add a custom `nginx.conf`
- [ ] Use a **multi-stage build** for a smaller image
- [ ] Deploy the container to a cloud server (AWS EC2)
