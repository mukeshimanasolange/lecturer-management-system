# Lecturer Management System: Docker Guide

This project has a Flask backend and an Nginx frontend. Docker Compose connects them so the frontend can proxy `/api/` requests to the backend.

## Prerequisites

- Docker Desktop (or Docker Engine with the Compose plugin)
- A Docker Hub account to publish images

The image names currently configured in `docker-compose.yml` are:

- `mukeshimanasolange/lecturer-management-backend`
- `mukeshimanasolange/lecturer-management-frontend`

Replace `mukeshimanasolange` with your Docker Hub username if you are publishing to a different account. Update the image names in `docker-compose.yml` to match.

## Build and tag the images

Run these commands from the project root. They build each image from its corresponding directory and tag it for Docker Hub:

```powershell
docker build -f backend/dockerfile -t mukeshimanasolange/lecturer-management-backend:latest ./backend
docker build -f frontend/dockerfile -t mukeshimanasolange/lecturer-management-frontend:latest ./frontend
```

You can confirm the images are available locally:

```powershell
docker image ls
```

To publish a versioned release as well as `latest`, add version tags (replace `1.0.0` as appropriate):

```powershell
docker tag mukeshimanasolange/lecturer-management-backend:latest mukeshimanasolange/lecturer-management-backend:1.0.0
docker tag mukeshimanasolange/lecturer-management-frontend:latest mukeshimanasolange/lecturer-management-frontend:1.0.0
```

## Run locally

Start the full application with Compose. Because the image names above match the Compose configuration, Compose uses the images you just built locally:

```powershell
docker compose up -d
```

Open the frontend at <http://localhost:8081>. The backend API is available at <http://localhost:5000/api/students>, and its health endpoint is <http://localhost:5000/api/health>.

Check the running services and logs:

```powershell
docker compose ps
docker compose logs -f
```

Stop the application:

```powershell
docker compose down
```

The frontend's `/api/` proxy expects a service named `backend` on the Compose network. Use Compose to run the complete application rather than starting the frontend container by itself.

## Push images to Docker Hub

Sign in, then push both tags. Run this from the project root:

```powershell
docker login
docker push mukeshimanasolange/lecturer-management-backend:latest
docker push mukeshimanasolange/lecturer-management-frontend:latest
```

If you created versioned tags, push those too:

```powershell
docker push mukeshimanasolange/lecturer-management-backend:1.0.0
docker push mukeshimanasolange/lecturer-management-frontend:1.0.0
```

## Deploy with Jenkins

The root-level `Jenkinsfile` builds both images, pushes a build-specific tag and
`latest` to Docker Hub, then updates the application with Docker Compose.

1. Create a Jenkins **Username with password** credential for your Docker Hub
   account and set its ID to `dockerhub-credentials`.
2. Create a Pipeline job pointing at this repository and configure it to build
   the branch you want to deploy.
3. Ensure the Jenkins agent is Linux-based and has Git, Docker Engine, and the
   Docker Compose v2 plugin installed. The agent's Docker daemon is the host
   where the application will run; the pipeline runs `docker compose up -d`
   there.
4. Run the job. Jenkins needs network access to Docker Hub and the agent must
   have permission to use Docker.

The pipeline uses the Docker Hub repositories named above. Change the image
names in the Jenkinsfile and `docker-compose.yml` if your Docker Hub username
or repository names differ. Since the repositories are public, deployment can
pull images without Docker Hub credentials.

## Pull and run on another computer

Make sure the other computer has Docker installed and that `docker-compose.yml` contains the image names you published. From the project root, explicitly download the images and start the application:

```powershell
docker compose pull
docker compose up -d
```

Compose starts both containers and connects them on its project network. Open <http://localhost:8081> on that computer. To stop the containers, run:

```powershell
docker compose down
```

For a private Docker Hub repository, run `docker login` on the other computer before pulling. For public repositories, sign-in is not required.
