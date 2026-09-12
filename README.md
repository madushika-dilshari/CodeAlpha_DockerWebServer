# CodeAlpha DevOps Internship - Task 4

This is my Task 4 submission for the CodeAlpha DevOps internship. I containerized a simple static web page using Docker and Nginx.

## What I did

I wrote a Dockerfile that uses Nginx as the base image, copies my HTML page into it, and exposes port 80. Then I built the image and ran it as a container, mapping it to port 8080 on my machine.

## Running it locally

Build the image:
docker build -t codealpha-web-server .

Run the container:
docker run -d -p 8080:80 --name my-web-container codealpha-web-server

Then open http://localhost:8080 in the browser.

## Things I practiced

Along with build and run, I also tried out docker ps, docker logs, docker stop, and docker start to understand the container lifecycle better.
