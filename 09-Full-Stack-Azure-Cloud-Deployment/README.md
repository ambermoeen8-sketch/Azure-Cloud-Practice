# Full-Stack Application Deployment on Microsoft Azure

**React Frontend | Node.js Backend | PostgreSQL | Docker | GitHub Container Registry | Azure Virtual Machines | VM Images | Load Balancer**

## 1. Project Overview

This project demonstrates how to deploy a full-stack web application on Microsoft Azure using modern cloud and DevOps technologies.

The application contains three main layers:

1. **Frontend:** React application built with Vite.
2. **Backend:** Node.js and Express REST API.
3. **Database:** PostgreSQL running inside a Docker container.

The React frontend was deployed using Azure Static Web Apps. The backend was containerized using Docker, pushed to GitHub Container Registry (GHCR), and deployed on two Ubuntu Virtual Machines.

An Azure Compute Gallery image was created from the first VM and used to create the second VM. Finally, an Azure Standard Public Load Balancer was configured to distribute incoming backend traffic between both VMs.

## 2. Project Architecture

```text
                  USER / BROWSER
                        |
                        v
              REACT FRONTEND
             Azure Static Web Apps
                        |
                        v
                NODE.JS BACKEND
                  REST API
                   Port 5000
                        |
              Azure Public Load
                    Balancer
                   /       \
                  /         \
                 v           v
          BACKEND VM1     BACKEND VM2
          Ubuntu 24.04    Ubuntu 24.04
          Docker          Docker
          Port 5000       Port 5000
                 \           /
                  \         /
                   v       v
                  POSTGRESQL
                   DATABASE
```

**Important:** In the practice setup, PostgreSQL was also containerized. A production deployment should use one shared database endpoint rather than independent database copies on each VM.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| React | Frontend development |
| Vite | Frontend development server and build tool |
| Node.js | Backend runtime |
| Express.js | REST API development |
| PostgreSQL 16 | Relational database |
| Docker | Containerization |
| Docker Network | Private container communication |
| GitHub | Source code management |
| GitHub Container Registry | Docker image storage |
| Azure Virtual Machines | Backend hosting |
| Azure Compute Gallery | VM image management |
| Azure Load Balancer | Traffic distribution |
| Azure Static Web Apps | Frontend hosting |

## 4. Frontend Deployment

### 4.1 Create React Application

The frontend was developed using React and Vite.

The project folder was:

```text
cloud-frontend
```

### 4.2 Push Frontend to GitHub

The frontend source code was uploaded to GitHub.

The repository was connected to Azure Static Web Apps.

### 4.3 Create Azure Static Web App

1. Open Azure Portal.
2. Search for **Static Web Apps**.
3. Click Create.
4. Select the resource group.
5. Enter the Static Web App name.
6. Select the appropriate hosting plan and region.
7. Connect the GitHub repository.
8. Select the branch.
9. Configure the build settings.
10. Review and create the resource.

### 4.4 GitHub Actions Deployment

Azure automatically created a GitHub Actions workflow.

Whenever code was pushed to the connected branch, GitHub Actions built and deployed the frontend.

**Result:** The React frontend became accessible through its Azure Static Web Apps URL.

## 5. Backend Development

### 5.1 Node.js and Express Setup

The backend project folder was:

```text
cloud-backend
```

The main application file was:

```text
server.js
```

The backend used the following packages:

- Express: To create REST API endpoints.
- CORS: To allow frontend requests.
- PostgreSQL (`pg`): To connect with PostgreSQL.
- dotenv: To load environment variables.

### 5.2 Backend Endpoints

Two important endpoints were configured:

| Endpoint | Purpose |
|---|---|
| `/` | Returns the VM name serving the request |
| `/api/health` | Checks backend and database connectivity |

The health endpoint performs a PostgreSQL query:

```sql
SELECT NOW();
```

This helps verify that the backend can communicate with the database.

### 5.3 Environment Variables

The backend used environment variables for configuration.

Example:

```env
PORT=5000
VM_NAME=backend-vm1
DB_HOST=postgres-db
DB_PORT=5432
DB_USER=admin
DB_PASSWORD=<YOUR_DB_PASSWORD>
DB_NAME=cloud_db
```

For the second VM, the VM name was changed to:

```env
VM_NAME=backend-vm2
```

**Security:** Never upload real passwords, connection strings, or secret values to GitHub.

## 6. PostgreSQL Setup Using Docker

### 6.1 Create Docker Network

A Docker network was created to allow the backend and PostgreSQL containers to communicate privately.

```bash
docker network create backend-network
```

### 6.2 Run PostgreSQL Container

PostgreSQL 16 was started using Docker:

```bash
docker run -d \
  --name postgres-db \
  --network backend-network \
  -e POSTGRES_USER=admin \
  -e POSTGRES_PASSWORD='<YOUR_DB_PASSWORD>' \
  -e POSTGRES_DB=cloud_db \
  postgres:16
```

### 6.3 Verify PostgreSQL Container

```bash
docker ps
```

Check the PostgreSQL logs:

```bash
docker logs postgres-db
```

**Why Docker Network?**

The backend container can communicate with PostgreSQL using the container name `postgres-db`.

The database port does not need to be publicly exposed. This keeps database communication private within the Docker network.

## 7. Backend Dockerization

### 7.1 Create Dockerfile

A Dockerfile was created in the backend project.

Example:

```dockerfile
FROM node:20

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 5000

CMD ["node", "server.js"]
```

### 7.2 Build Docker Image

```bash
docker build -t cloud-backend:v1 .
```

### 7.3 Verify Docker Image

```bash
docker images
```

### 7.4 Run Backend Container

```bash
docker run -d \
  --name backend-container \
  --network backend-network \
  -p 5000:5000 \
  -e VM_NAME=backend-vm1 \
  -e DB_HOST=postgres-db \
  -e DB_PORT=5432 \
  -e DB_USER=admin \
  -e DB_PASSWORD='<YOUR_DB_PASSWORD>' \
  -e DB_NAME=cloud_db \
  cloud-backend:v1
```

### 7.5 Verify Backend

```bash
docker ps
```

Test the API locally:

```bash
curl http://localhost:5000/
```

Test database connectivity:

```bash
curl http://localhost:5000/api/health
```

## 8. Push Docker Image to GitHub Container Registry

GitHub Container Registry (GHCR) was used to store and distribute Docker images.

### 8.1 Create GitHub Personal Access Token

A GitHub Personal Access Token was created with the required package permissions.

The token was used for authentication.

**Never add the actual token to project documentation or GitHub.**

### 8.2 Login to GHCR

```bash
echo YOUR_GITHUB_TOKEN | docker login ghcr.io -u YOUR_GITHUB_USERNAME --password-stdin
```

### 8.3 Tag Docker Image

```bash
docker tag cloud-backend:v2 ghcr.io/ambermoeen8-sketch/cloud-backend:v2
```

### 8.4 Push Docker Image

```bash
docker push ghcr.io/ambermoeen8-sketch/cloud-backend:v2
```

The image was uploaded to:

```text
ghcr.io/ambermoeen8-sketch/cloud-backend:v2
```

### 8.5 Pull Image on Azure VM

On the second VM, the image was downloaded using:

```bash
docker pull ghcr.io/ambermoeen8-sketch/cloud-backend:v2
```

## 9. Deploy Backend on Azure Virtual Machine 1

### 9.1 Create Ubuntu VM

The first backend VM was created with these settings:

| Setting | Value |
|---|---|
| VM Name | backend-vm1 |
| Operating System | Ubuntu 24.04 |
| Application Port | 5000 |
| Backend Container | backend-container |

### 9.2 Install Docker

Connect to the VM using SSH and install Docker.

Verify the installation:

```bash
docker --version
```

### 9.3 Deploy Backend

Pull the backend image and run the PostgreSQL and backend containers using the Docker network and environment configuration.

### 9.4 Configure Network Security Group

An inbound rule was created to allow:

| Setting | Value |
|---|---|
| Protocol | TCP |
| Port | 5000 |
| Action | Allow |

SSH access was configured separately.

### 9.5 Test Backend

```bash
curl http://localhost:5000/
```

```bash
curl http://localhost:5000/api/health
```

## 10. Create Azure Compute Gallery Image

Azure Compute Gallery was used to create a reusable image of the backend VM.

### 10.1 Create Gallery

1. Open Azure Portal.
2. Search for Azure Compute Galleries.
3. Click Create.
4. Enter the gallery name:

```text
amber-gallery
```

5. Select the resource group.
6. Review and create.

### 10.2 Create Image Definition

The image definition was configured as:

| Setting | Value |
|---|---|
| Gallery | amber-gallery |
| Image Definition | backend-image |
| OS | Linux |
| OS State | Specialized |

### 10.3 Create Image Version

The image version was:

```text
1.0.0
```

The image was created from the first backend VM.

**Why Specialized Image?**

A specialized image preserves the existing machine configuration and user accounts. It was used in this practice project to create a second VM from the configured backend environment.

## 11. Create Backend VM 2 from Image

The second backend VM was created using the Azure Compute Gallery image.

| Setting | Value |
|---|---|
| VM Name | backend-vm2 |
| Image | backend-image |
| Image Version | 1.0.0 |
| OS | Ubuntu |

### 11.1 Fix Hostname

After creating VM2, it initially showed the hostname of VM1.

The hostname was changed:

```bash
sudo hostnamectl set-hostname backend-vm2
```

Verify:

```bash
hostname
```

### 11.2 Configure Backend Identity

The backend container was configured with:

```env
VM_NAME=backend-vm2
```

This allowed us to identify which VM handled a request.

### 11.3 Test Backend on VM2

```bash
curl http://localhost:5000/
```

```bash
curl http://localhost:5000/api/health
```

The backend was responding locally.

The public browser request initially failed because the required inbound TCP 5000 rule was missing. Adding the appropriate NSG rule resolved the issue.

## 12. Configure Azure Load Balancer

An Azure Standard Public Load Balancer was created to distribute incoming backend requests between VM1 and VM2.

### 12.1 Create Load Balancer

| Setting | Value |
|---|---|
| Name | backend-load-balancer |
| SKU | Standard |
| Type | Public |
| Frontend IP | frontend-public-ip |
| Backend Pool | backend-pool |

A Standard static public IP was configured for the frontend.

### 12.2 Create Backend Pool

The backend pool was named:

```text
backend-pool
```

The following VM network interfaces were added:

- backend-vm1
- backend-vm2

### 12.3 Create Health Probe

The health probe was configured as:

| Setting | Value |
|---|---|
| Name | backend-health-probe |
| Protocol | TCP |
| Port | 5000 |
| Interval | 5 seconds |
| Unhealthy Threshold | 2 |

The probe checks whether the backend service is responding on port 5000.

### 12.4 Create Load Balancing Rule

The load balancing rule was configured:

| Setting | Value |
|---|---|
| Name | backend-lb-rule |
| Protocol | TCP |
| Frontend Port | 5000 |
| Backend Port | 5000 |
| Backend Pool | backend-pool |
| Health Probe | backend-health-probe |
| Session Persistence | None |
| Idle Timeout | 4 minutes |
| Floating IP | Disabled |

### 12.5 Configure NSG Rules

Both backend VMs must allow the required inbound backend traffic.

The NSG configuration must also permit the Azure Load Balancer health probe.

For a production setup, restrict application access to the intended sources rather than opening the backend port to everyone.

## 13. Test Load Balancer

After configuring the Load Balancer, its public IP was used to access the backend.

Example:

```text
http://<LOAD_BALANCER_PUBLIC_IP>:5000/
```

The root endpoint returned the VM name.

Example responses:

```json
{
  "message": "Backend is running",
  "vm": "backend-vm1"
}
```

or:

```json
{
  "message": "Backend is running",
  "vm": "backend-vm2"
}
```

Repeated requests can demonstrate traffic distribution between healthy backend instances. Exact distribution is not guaranteed to alternate because the load balancer uses its configured distribution behavior.

The health endpoint was tested:

```text
http://<LOAD_BALANCER_PUBLIC_IP>:5000/api/health
```

A successful response confirmed backend and database connectivity for the responding instance.

## 14. Issues Faced and Solutions

### Issue 1: GHCR Permission Denied

**Problem:** Docker image push failed with a `permission_denied` error.

**Reason:** GitHub authentication or package permissions were incorrect.

**Solution:**

- Checked Personal Access Token permissions.
- Logged in again to GHCR.
- Re-tagged the image.
- Pushed the image again.

### Issue 2: VM2 Had VM1 Hostname

**Problem:** The second VM showed the hostname of the first VM.

**Reason:** The Specialized image preserved the original machine identity.

**Solution:**

```bash
sudo hostnamectl set-hostname backend-vm2
```

### Issue 3: Backend Worked Locally but Not Publicly

**Problem:** The backend responded to localhost requests but failed through the VM's public IP.

**Reason:** The NSG inbound rule for TCP port 5000 was missing.

**Solution:** Added the required inbound rule and tested the public endpoint again.

### Issue 4: Database Connectivity

**Problem:** Backend database connectivity depended on the PostgreSQL container and Docker network.

**Solution:**

- Created `backend-network`.
- Connected PostgreSQL and backend containers to the same network.
- Used `postgres-db` as the database hostname.
- Verified the health endpoint.

## 15. Important Production Architecture Improvement

In this practice project, PostgreSQL was running inside Docker. Creating VM2 from a Specialized image can also copy the PostgreSQL container and its local data.

However, two independent PostgreSQL containers do not automatically synchronize their data.

For a production architecture:

1. Use Azure Database for PostgreSQL as a shared database service.
2. Configure both backend VMs to connect to the same database endpoint.
3. Keep database access private and restricted.
4. Store secrets in a secure service such as Azure Key Vault.
5. Use HTTPS for frontend and API communication.
6. Apply least-privilege access to Azure resources.

This makes both backend instances work with the same application data.

## 16. Final Project Checklist

- [x] React frontend developed.
- [x] Frontend uploaded to GitHub.
- [x] Azure Static Web App created.
- [x] GitHub Actions deployment configured.
- [x] Node.js backend developed.
- [x] REST API endpoints configured.
- [x] PostgreSQL container created.
- [x] Docker network created.
- [x] Backend Docker image built.
- [x] Backend container deployed.
- [x] Docker image pushed to GHCR.
- [x] Ubuntu VM1 configured.
- [x] Azure Compute Gallery created.
- [x] Backend VM image created.
- [x] Ubuntu VM2 created from image.
- [x] VM2 hostname corrected.
- [x] Azure Load Balancer created.
- [x] Backend pool configured.
- [x] Health probe configured.
- [x] Load balancing rule configured.
- [x] Backend endpoints tested.

## 17. Skills Learned

Through this project, I practiced:

- Full-stack application deployment.
- React frontend hosting.
- Node.js and Express backend development.
- REST API configuration.
- PostgreSQL database connectivity.
- Docker image creation and container management.
- Docker networking.
- GitHub Container Registry.
- Azure Linux Virtual Machines.
- Azure Compute Gallery.
- VM image creation and reuse.
- Network Security Group configuration.
- Azure Load Balancer setup.
- Health probes and backend traffic distribution.
- Troubleshooting cloud deployment issues.

## 18. Conclusion

This project provided practical experience in deploying a full-stack application on Microsoft Azure.

It connected frontend hosting, backend APIs, database connectivity, Docker containerization, image management, virtual machine deployment, and load balancing into one end-to-end cloud deployment workflow.

The project demonstrates foundational skills in cloud infrastructure, application deployment, and DevOps practices.
