# React Application Dockerization and Docker Hub

**React + Vite | Docker | Dockerfile | Nginx | Docker Hub**

## 1. Project Overview

The purpose of this practical task was to create a React application using Vite, containerize it using Docker, run it inside a Docker container, and publish the Docker image to Docker Hub.

The application was first tested locally and then packaged into a Docker image using a multi-stage Dockerfile.
**Docker Hub Repository:**  
https://hub.docker.com/r/amber099/react-app

**Published Image:**  
`amber099/react-app:v1`

**Project Details**

| Item | Value |
|---|---|
| Frontend | React + Vite |
| Source Code Repository | react-docker-project |
| Docker Image | react-app:v1 |
| Docker Container | react-container |
| Docker Hub Username | amber099 |
| Docker Hub Image | amber099/react-app:v1 |
| Local URL | http://localhost:8080 |

## 2. Tools and Technologies Used

| Technology | Purpose |
|---|---|
| React | Frontend development |
| Vite | React project setup and build |
| Node.js | JavaScript runtime and build environment |
| npm | Dependency management |
| Visual Studio Code | Code editor |
| Docker Desktop | Docker environment on Windows |
| Dockerfile | Instructions for building the image |
| Nginx | Serving production React files |
| Docker Hub | Hosting Docker images |
| GitHub | Source code version control |
| WSL 2 | Linux environment for Docker Desktop |

## 3. Create React Application Using Vite

A React application was created using Vite.

### Commands

```bash
npm create vite@latest . -- --template react
npm install
npm run dev
```

### Explanation

- `npm create vite@latest` creates a new Vite project.
- `npm install` installs the required dependencies.
- `npm run dev` starts the development server.

### Why?

Vite provides a fast development environment and generates the necessary React project structure.

### What I Learned

- How to create a React application.
- How to install dependencies using npm.
- How to run a frontend application locally.

## 4. Push Source Code to GitHub

The React application source code was pushed to GitHub.

**Repository:** `react-docker-project`

**GitHub Account:** `ambermoeen8-sketch`

### Why?

GitHub stores the source code remotely and provides version control. It also supports collaboration and automated deployment workflows.

### What I Learned

- Difference between local and remote repositories.
- How to maintain project source code on GitHub.
- Why version control is important.

## 5. Configure Azure Static Web Apps Workflow

An Azure Static Web Apps GitHub Actions workflow was used/attempted for automated deployment.

During the build process, Vite generated the production files inside the `dist` directory.

Initially, the workflow expected the `build` directory.

### Correct Vite Configuration

```yaml
app_location: "/"
api_location: ""
output_location: "dist"
```

### Why?

Vite normally generates production files inside `dist`, whereas some other frontend frameworks use `build`.

The deployment workflow must point to the correct output directory.

**Important:** The final successful Azure Static Web Apps deployment was not confirmed during this practical task.

### What I Learned

- How GitHub Actions supports automated deployment.
- What `output_location` means.
- Why build configuration must match the frontend framework.

## 6. Configure Docker Desktop and WSL 2

Initially, Docker Desktop could not connect to the Docker Engine.

The terminal displayed an error indicating that the Docker API pipe was unavailable.

### Problem

Docker commands could not communicate with the Docker Engine.

### Solution

1. Completed the WSL installation/setup.
2. Opened Docker Desktop.
3. Started Docker Engine.
4. Verified Docker connectivity.

### Verification Command

```bash
docker info
```

### Why?

Docker CLI sends commands to Docker Engine. The Docker Engine must be running to build images and start containers.

### What I Learned

- Difference between Docker CLI and Docker Engine.
- Docker Desktop uses WSL 2 as its Linux backend.
- How to verify Docker Engine status.

## 7. Create Dockerfile

A file named `Dockerfile` was created in the root directory of the React project.

### Dockerfile Code

```dockerfile
FROM node:22-alpine AS build

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

RUN npm run build

FROM nginx:alpine

COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### Explanation

| Instruction | Purpose |
|---|---|
| `FROM node:22-alpine AS build` | Creates the Node.js build stage |
| `WORKDIR /app` | Sets the working directory |
| `COPY package*.json ./` | Copies package files |
| `RUN npm install` | Installs dependencies |
| `COPY . .` | Copies application source code |
| `RUN npm run build` | Generates production files |
| `FROM nginx:alpine` | Creates the final Nginx stage |
| `COPY --from=build` | Copies production files from the build stage |
| `EXPOSE 80` | Documents the container's web port |
| `CMD` | Starts the Nginx web server |

### Why Multi-Stage Build?

The first stage uses Node.js to build the React application.

The second stage uses Nginx to serve the generated production files.

The final image does not need the complete Node.js development environment, which helps reduce image size.

### What I Learned

- What a Dockerfile is.
- How Docker builds an image.
- How multi-stage builds work.
- How Nginx serves production React files.

## 8. Create .dockerignore File

A `.dockerignore` file was created in the project root.

### Configuration

```text
node_modules
.git
.gitignore
Dockerfile
README.md
dist
```

### Why?

Docker uses the build context when building an image.

Unnecessary files should be excluded to reduce the build context and avoid copying unwanted files.

### What I Learned

`.dockerignore` controls which files Docker excludes during the image build process.

## 9. Build Docker Image

The React application was packaged into a Docker image.

### Command

```bash
docker build -t react-app:v1 .
```

### Explanation

- `docker build` builds a Docker image.
- `-t` assigns a name and tag.
- `react-app` is the image name.
- `v1` is the image version.
- `.` represents the current directory as the build context.

### Verify Image

```bash
docker images
```

### Why?

A Docker image is a packaged template used to create containers.

### What I Learned

How to build an image from a Dockerfile and verify it locally.

## 10. Run Docker Container

After building the image, a container was started.

### Command

```bash
docker run -d -p 8080:80 --name react-container react-app:v1
```

### Explanation

| Option | Meaning |
|---|---|
| `-d` | Runs the container in the background |
| `-p 8080:80` | Maps host port 8080 to container port 80 |
| `--name` | Assigns a container name |
| `react-app:v1` | Specifies the image to run |

### Verify Container

```bash
docker ps
```

### Browser Testing

Open:

```text
http://localhost:8080
```

The React application opened successfully in the browser.

### Why?

The Nginx server runs inside the container on port 80. Port mapping makes it accessible through port 8080 on the local computer.

### What I Learned

- Difference between an image and a container.
- How to run containers in the background.
- How Docker port mapping works.
- How to test a containerized website.

## 11. Login to Docker Hub

Docker Hub was used to store and share the Docker image.

### Command

```bash
docker login -u amber099
```

Docker authentication was completed successfully.

### Why?

Authentication is required to upload Docker images to a user's Docker Hub account.

**Security Note:** Never share Docker Hub passwords or access tokens in project documentation.

### What I Learned

How to authenticate Docker CLI with a remote container registry.

## 12. Tag Docker Image for Docker Hub

The local Docker image was tagged with the Docker Hub repository name.

### Command

```bash
docker tag react-app:v1 amber099/react-app:v1
```

### Explanation

The image name follows this structure:

```text
username/repository:tag
```

For this project:

- Username: `amber099`
- Repository: `react-app`
- Tag: `v1`

### Verify Image

```bash
docker images
```

### Why?

Docker uses the repository-qualified image name to identify where the image should be uploaded.

Tagging does not rebuild the image. It creates another reference to the same image.

### What I Learned

How Docker image tagging works and why registry names are required.

## 13. Push Docker Image to Docker Hub

The Docker image was uploaded to Docker Hub.

### Command

```bash
docker push amber099/react-app:v1
```

### Docker Hub Repository

```text
amber099/react-app
```

### Image Tag

```text
v1
```

### Why?

Publishing an image to Docker Hub makes it available to download on another computer or an Azure Virtual Machine.

### What I Learned

- How `docker push` works.
- How Docker Hub stores images.
- How container images can be shared between environments.

## 14. Important Docker Concepts

| Concept | Explanation |
|---|---|
| Docker Image | A packaged, read-only template used to create containers. |
| Docker Container | A running instance of a Docker image. |
| Dockerfile | A file containing instructions for building an image. |
| Docker Engine | The service responsible for building and running containers. |
| Docker Hub | A remote registry for storing and sharing Docker images. |
| Port Mapping | Connects a host port to a container port. |
| Nginx | A web server used to serve the React production files. |
| Multi-Stage Build | Uses separate stages for building and running an application. |
| WSL 2 | Provides a Linux environment for Docker Desktop on Windows. |

## 15. Issues Faced and Solutions

### Issue 1: Docker Engine Connection Error

**Problem:** Docker commands could not connect to the Docker Engine.

**Reason:** Docker Desktop was not properly connected to its backend.

**Solution:**

- Completed WSL setup.
- Opened Docker Desktop.
- Started Docker Engine.
- Verified using `docker info`.

### Issue 2: Vite Build Output Directory

**Problem:** The Azure Static Web Apps workflow expected a `build` folder.

**Reason:** Vite generated production files inside `dist`.

**Solution:**

Changed the workflow configuration:

```yaml
output_location: "dist"
```

**Result:** The correct Vite output directory was identified. Final Azure deployment success was not confirmed.

## 16. Final Project Outcome

The following tasks were completed successfully:

- [x] React application created using Vite.
- [x] npm dependencies installed.
- [x] Application tested locally.
- [x] Source code pushed to GitHub.
- [x] Docker Desktop configured.
- [x] WSL setup completed.
- [x] Dockerfile created.
- [x] Multi-stage Docker build configured.
- [x] `.dockerignore` created.
- [x] Docker image `react-app:v1` built.
- [x] Container `react-container` started.
- [x] Application tested at `http://localhost:8080`.
- [x] Docker Hub authentication completed.
- [x] Image tagged for Docker Hub.
- [x] Image pushed to Docker Hub.
- [x] Docker Hub repository and tag verified.

## 17. Next Step: Deploy React Container on Azure VM

The next logical step is to deploy the published Docker image on an Azure Linux Virtual Machine.

Planned workflow:

1. Create an Ubuntu Virtual Machine.
2. Connect through SSH.
3. Install Docker.
4. Pull the image from Docker Hub.
5. Run the container.
6. Configure the required NSG inbound rule.
7. Open the VM's public IP in a browser.

### Planned Pull Command

```bash
docker pull amber099/react-app:v1
```

### Planned Run Command

```bash
docker run -d \
  -p 80:80 \
  --name react-container \
  amber099/react-app:v1
```

**Note:** Azure VM deployment was planned but was not completed in this practical task.

## 18. What I Learned

Through this practical task, I learned:

- React project creation using Vite.
- npm dependency management.
- GitHub source code management.
- Azure Static Web Apps workflow configuration.
- Docker Desktop and WSL 2 setup.
- Dockerfile creation.
- Multi-stage Docker builds.
- Nginx configuration for frontend hosting.
- Docker image building and tagging.
- Container execution and port mapping.
- Docker Hub authentication.
- Publishing Docker images to a remote registry.
- Basic troubleshooting of Docker and deployment configuration.

## 19. Conclusion

This practical task provided hands-on experience with React application containerization.

I created a React application, built a production version using Vite, configured a multi-stage Dockerfile, served the application through Nginx, and successfully ran it inside a Docker container.

Finally, I published the Docker image to Docker Hub so it could be reused on another machine or deployed to cloud infrastructure in a future task.

This practical strengthened my understanding of frontend containerization and the basic Docker image publishing workflow.
