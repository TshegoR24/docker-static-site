# Docker Static Site

A simple static HTML website containerised with Docker and served via Nginx.

## What I learned
- Writing a Dockerfile
- Building and running Docker images
- Pushing images to Docker Hub

## How to run locally
```bash
docker pull YOUR_DOCKERHUB_USERNAME/docker-static-site:v1
docker run -d -p 8080:80 YOUR_DOCKERHUB_USERNAME/docker-static-site:v1
```
Then visit http://localhost:8080

## Tech Stack
- Docker
- Nginx (alpine)
- HTML/CSS
```

---

**Your folder structure should look like this:**
```
docker-static-site/
├── app/
│   └── index.html
├── Dockerfile
└── README.md
