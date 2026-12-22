# Task 3 — Deploy Two Node.js Applications on One Azure VM

## 3.1 Objective

The objective of this practical is to create a second Node.js application locally, upload it to GitHub, and deploy it on the same Azure Virtual Machine where the first application is already running.

Both applications will run simultaneously using different ports:

| Application | Port | Access |
|---|---:|---|
| App 1 | 3000 | `/` |
| App 2 | 3001 | `/app2/` |

Nginx will work as a reverse proxy and route incoming requests to the correct Node.js application.

## 3.2 Create the Second Node.js Application Locally

Open Git Bash or a terminal on your local computer.

### Step 1: Create a project folder

```bash
mkdir Node-app-2
cd Node-app-2
```

### Step 2: Initialize the Node.js project

```bash
npm init -y
```

This command creates a `package.json` file containing project information and dependencies.

### Step 3: Install Express

```bash
npm install express
```

Express is a Node.js framework used to create web applications and APIs.

### Step 4: Create `app.js`

Create a file named `app.js` and add the following code:

```javascript
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.send('<h1>Hello from App 2 - Port 3001</h1>');
});

app.listen(3001, '0.0.0.0', () => {
  console.log('App 2 running on port 3001');
});
```

### Step 5: Run the application locally

```bash
node app.js
```

The application should start on port `3001`.

Open the following URL in your browser:

```text
http://localhost:3001
```

You should see:

**Hello from App 2 - Port 3001**

## 3.3 Push the Second Application to GitHub

### Step 1: Create a GitHub repository

1. Open GitHub.
2. Click **New repository**.
3. Enter a repository name, for example `Node-app-2`.
4. Choose Public or Private.
5. Create an empty repository.

### Step 2: Create a `.gitignore` file

Inside your local project folder, create `.gitignore` and add:

```text
node_modules/
.env
```

This prevents dependencies and environment secrets from being uploaded.

### Step 3: Initialize Git

Run these commands inside the project directory:

```bash
git init
git status
git add .
git commit -m "Create second Node app"
git branch -M main
```

### Step 4: Connect the GitHub repository

Replace the URL with your own repository URL:

```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
```

If a remote already exists, inspect it first:

```bash
git remote -v
```

### Step 5: Push the project

```bash
git push -u origin main
```

Your second Node.js application is now uploaded to GitHub.

## 3.4 Clone the Second Application on the Azure VM

Connect to the same Ubuntu VM where the first application is running.

### Step 1: Navigate to the home directory

```bash
cd ~
```

### Step 2: Clone the second repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
```

### Step 3: Enter the project directory

```bash
cd YOUR_REPO
```

### Step 4: Install dependencies

```bash
npm install
```

This installs the packages listed in `package.json`.

## 3.5 Run Both Applications Using PM2

PM2 is a process manager for Node.js applications. It keeps applications running in the background and helps manage their processes.

### Step 1: Start the first application

```bash
cd ~/node-app
pm2 start app.js --name app1
```

### Step 2: Start the second application

Use the actual folder name of your second repository:

```bash
cd ~/YOUR_SECOND_APP
pm2 start app.js --name app2
```

### Step 3: Check both applications

```bash
pm2 status
```

Both applications should appear in the PM2 process list.

### Step 4: Save the PM2 process list

```bash
pm2 save
```

If PM2 startup configuration has not already been completed, run:

```bash
pm2 startup
```

Then execute the exact command printed by PM2 and run `pm2 save` again.

### Step 5: Test both applications from the VM

```bash
curl http://127.0.0.1:3000
curl http://127.0.0.1:3001
```

Each command should return the response from its respective application.

## 3.6 Configure Nginx for Both Applications

Nginx is a web server that can act as a reverse proxy. It receives browser requests and forwards them to the correct local application.

In this practical:

- `/` routes to App 1 on port 3000.
- `/app2/` routes to App 2 on port 3001.

### Step 1: Open the Nginx configuration

```bash
sudo nano /etc/nginx/sites-available/default
```

### Step 2: Configure both applications

Add or update the server configuration:

```nginx
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location /app2/ {
        proxy_pass http://127.0.0.1:3001/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

Save the file and exit the editor.

### Step 3: Test the Nginx configuration

```bash
sudo nginx -t
```

If the configuration test is successful, reload Nginx:

```bash
sudo systemctl reload nginx
```

### Step 4: Allow HTTP traffic

In Azure Portal:

1. Open your Virtual Machine.
2. Go to **Networking**.
3. Open the Network Security Group.
4. Add an inbound rule allowing TCP port `80` from the required source.

For normal access through Nginx, users do not need direct access to ports 3000 and 3001.

### Step 5: Test both applications

Replace `VM_PUBLIC_IP` with the actual public IP of your VM.

**App 1:**

```text
http://VM_PUBLIC_IP/
```

**App 2:**

```text
http://VM_PUBLIC_IP/app2/
```

The first URL should display App 1, while the second should display App 2.

**Important:** The `/app2/` path is configured in Nginx. It is not an Azure feature. The trailing slash in `proxy_pass` affects how Nginx forwards the URL path to the backend.

## 3.7 Understanding the Architecture

| Component | Purpose |
|---|---|
| Node.js | Runs the application code |
| Express | Handles HTTP requests and routes |
| GitHub | Stores the application source code |
| PM2 | Manages Node.js processes |
| Nginx | Receives browser requests and routes them |
| Azure VM | Provides the cloud computing environment |
| NSG | Controls allowed network traffic |

### Request Flow

```text
Browser
   |
   | HTTP Request (Port 80)
   v
Nginx
   |
   |---- / --------> Node.js App 1 (Port 3000)
   |
   |---- /app2/ ---> Node.js App 2 (Port 3001)
```

## 3.8 Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| Only one application works | Both applications use the same port or one process is stopped. | Use ports 3000 and 3001. Check `pm2 status`. |
| Port 3001 is not accessible | Application is stopped or listening on the wrong interface. | Check PM2 logs and confirm the application listens on `0.0.0.0`. |
| `/app2/` returns 404 | Nginx path mapping and Express routes do not match. | Test `curl http://127.0.0.1:3001` and inspect the Nginx configuration. |
| 502 Bad Gateway | Nginx cannot reach the Node.js application. | Check PM2 status, application port and `proxy_pass`. |
| GitHub changes do not appear on the VM | GitHub does not automatically update an existing clone. | Run `git pull` inside the correct repository and restart the matching PM2 process. |

## 3.9 Verification Checklist

- [ ] Created the second Node.js project locally.
- [ ] Installed Express.
- [ ] Created `app.js` using port 3001.
- [ ] Created a GitHub repository.
- [ ] Pushed the second application to GitHub.
- [ ] Cloned the repository on the Azure VM.
- [ ] Installed dependencies on the VM.
- [ ] Started both applications using PM2.
- [ ] Verified both applications using `curl`.
- [ ] Configured Nginx for both applications.
- [ ] Tested both URLs through the VM public IP.

## 3.10 Final Result

Successfully deployed two Node.js applications on a single Azure Virtual Machine using separate ports. PM2 manages both application processes, while Nginx routes browser requests to the correct application using different URL paths.

This practical demonstrates GitHub integration, Node.js deployment, process management, reverse proxy configuration and multi-application hosting on a single VM.
