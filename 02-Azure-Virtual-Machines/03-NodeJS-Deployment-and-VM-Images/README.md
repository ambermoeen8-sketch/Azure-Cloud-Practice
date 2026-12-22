# Azure Node.js Application Deployment, PM2, Nginx and VM Images

## 1. Practical Overview

In this practical, a Node.js application was deployed on Ubuntu Virtual Machines hosted on Microsoft Azure.

The practical covered:

- Cloning a Node.js application from GitHub.
- Installing Node.js and npm.
- Running the application on port 3000.
- Deploying the application on a second VM.
- Managing the application using PM2.
- Configuring Nginx as a reverse proxy.
- Creating a custom VM image.
- Deploying a new VM using the custom image.

# TASK 1 — Clone Node.js Application and Run It on Ubuntu VM

## 1.1 What Was the Goal?

The goal was to connect to an Ubuntu VM using SSH, download a Node.js project from GitHub, install its dependencies, start the application, and make it accessible through a web browser.

## 1.2 Check Git Installation

First, check whether Git is available:

```bash
git --version
```

Clone the GitHub repository:

```bash
git clone https://github.com/ambermoeen8-sketch/node-app.git
```

Navigate into the project directory:

```bash
cd node-app
```

List the project files:

```bash
ls
```

**GitHub Repository:** [ambermoeen8-sketch/node-app](https://github.com/ambermoeen8-sketch/node-app)

Git is a version-control tool, while GitHub hosts remote repositories. The `git clone` command downloads the repository and its history into a new folder.

## 1.3 Install Node.js and npm

Update the Ubuntu package list:

```bash
sudo apt update
```

Install Node.js and npm:

```bash
sudo apt install nodejs npm -y
```

Verify the installation:

```bash
node -v
npm -v
```

| Tool | Purpose |
|---|---|
| Node.js | Executes JavaScript outside a web browser. |
| npm | Installs and manages Node.js project dependencies. |

## 1.4 Install Dependencies and Run the Application

Install the required project dependencies:

```bash
npm install
```

Start the application:

```bash
node app.js
```

The `npm install` command reads `package.json` and installs the required packages into the `node_modules` directory.

The `node app.js` command starts the Node.js application.

**Note:** When running the application directly through Node.js, the process remains attached to the terminal. Stopping the process or closing its session may stop the application.

## 1.5 Make the Application Accessible Outside the VM

For external access, the Node.js application should listen on all network interfaces instead of only localhost.

Example configuration in `app.js`:

```javascript
app.listen(3000, '0.0.0.0', () => {
    console.log('Server running on port 3000');
});
```

### Configure the Azure Network Security Group

1. Open Azure Portal.
2. Navigate to Virtual Machines.
3. Select your Ubuntu VM.
4. Open Networking.
5. Select Add inbound port rule.
6. Set destination port to `3000`.
7. Select protocol `TCP`.
8. Configure the source according to your access requirements.
9. Save the rule.

Open the application in a browser:

```text
http://PUBLIC_IP:3000
```

Replace `PUBLIC_IP` with the VM's actual Public IP.

### Why Was Port 3000 Opened?

The Node.js application was listening on port 3000. Azure Network Security Groups control incoming and outgoing network traffic.

If inbound TCP port 3000 is blocked, external users cannot access the application even when Node.js is running.

# TASK 2 — Deploy Application on a Second VM

## 2.1 Why Create a Second VM?

The purpose was to practise deploying the same Node.js application on another Ubuntu Virtual Machine.

This helps understand how applications can be deployed across multiple servers.

## 2.2 Connect to the Second VM

Open Git Bash and connect using SSH:

```bash
ssh -i "PATH_TO_KEY.pem" azureuser@SECOND_VM_PUBLIC_IP
```

Replace the key path and Public IP with the actual values.

## 2.3 Install Required Packages

Update the package list:

```bash
sudo apt update
```

Install Node.js and npm:

```bash
sudo apt install nodejs npm -y
```

Clone the application repository:

```bash
git clone https://github.com/ambermoeen8-sketch/node-app.git
```

Navigate into the project:

```bash
cd node-app
```

Install dependencies:

```bash
npm install
```

The second VM is now prepared with the application source code and its dependencies.

# TASK 3 — Manage Node.js Application Using PM2

## 3.1 What Is PM2?

PM2 is a process manager for Node.js applications.

When an application is started using `node app.js`, it runs in the foreground and remains attached to the terminal.

PM2 helps run applications in the background, monitor their status, and restart them when required.

## 3.2 Install PM2

Install PM2 globally:

```bash
sudo npm install -g pm2
```

## 3.3 Start the Application Using PM2

Run:

```bash
pm2 start app.js --name app1
```

This starts the Node.js application and assigns it the name `app1`.

## 3.4 Check PM2 Status

```bash
pm2 status
```

This displays the status of managed applications.

## 3.5 Important PM2 Commands

| Command | Purpose |
|---|---|
| `pm2 start app.js --name app1` | Starts the application. |
| `pm2 status` | Displays application status. |
| `pm2 logs app1` | Displays application logs. |
| `pm2 restart app1` | Restarts the application. |
| `pm2 stop app1` | Stops the application. |
| `pm2 delete app1` | Removes the application from PM2 management. |

## 3.6 Configure PM2 to Start After Reboot

Run:

```bash
pm2 startup
```

PM2 will display a command that needs to be executed with administrator privileges.

Copy and execute the exact command displayed by PM2.

Then save the current process list:

```bash
pm2 save
```

This configures PM2 to restore the saved applications after a system reboot.

### Difference Between Node.js and PM2

| Node.js | PM2 |
|---|---|
| Runs the JavaScript application. | Manages the application process. |
| Executes `app.js`. | Starts, stops, restarts and monitors the app. |
| Provides the runtime environment. | Helps keep the application running in the background. |

# TASK 4 — Configure Nginx as a Reverse Proxy

## 4.1 What Is Nginx?

Nginx is a web server that can also work as a reverse proxy.

In this practical, Nginx was used to receive browser requests on HTTP port 80 and forward them to the Node.js application running on port 3000.

This allows users to access the application without specifying `:3000` in the browser.

## 4.2 Install Nginx

Install Nginx:

```bash
sudo apt install nginx -y
```

Check its status:

```bash
sudo systemctl status nginx
```

Enable Nginx to start automatically after reboot:

```bash
sudo systemctl enable nginx
```

## 4.3 Configure Nginx

Open the default Nginx configuration file:

```bash
sudo nano /etc/nginx/sites-available/default
```

Configure the reverse proxy:

```nginx
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Save the file and exit the editor.

## 4.4 Test Nginx Configuration

Check whether the configuration contains any syntax errors:

```bash
sudo nginx -t
```

If the configuration is valid, reload Nginx:

```bash
sudo systemctl reload nginx
```

## 4.5 Configure Azure Networking

In Azure Portal:

1. Open the VM.
2. Navigate to Networking.
3. Add an inbound rule for TCP port `80`.
4. Configure the source according to your access requirements.
5. Save the rule.

Open the application using:

```text
http://VM_PUBLIC_IP
```

Now Nginx receives the browser request on port 80 and forwards it internally to the Node.js application on port 3000.

### How Does a Reverse Proxy Work?

```text
Browser
   |
   | HTTP Request (Port 80)
   |
 Nginx
   |
   | Internal Request (Port 3000)
   |
 Node.js Application
   |
   | Response
   |
 Browser
```

### Node.js vs Nginx

| Node.js | Nginx |
|---|---|
| Runs the application logic. | Receives and forwards web requests. |
| Application listens on port 3000. | Public HTTP traffic is received on port 80. |
| Handles application functionality. | Works as a web server and reverse proxy. |

**Important:** When Nginx is used as the public entry point, port 3000 generally does not need to be exposed to the entire internet. It can remain accessible internally.

# TASK 5 — Create a Custom Azure VM Image

## 5.1 What Is a VM Image?

A Virtual Machine image is a reusable template used to create new virtual machines.

It can contain an operating system and the software and configuration captured from a prepared source VM.

Instead of installing and configuring everything from the beginning, we can create another VM using the custom image.

## 5.2 Create the VM Image

Typical Azure Portal workflow:

1. Open Azure Portal.
2. Navigate to Virtual Machines.
3. Select the source VM.
4. Stop and deallocate the VM if required by the image capture workflow.
5. Select Capture or Create image, depending on the available portal option.
6. Enter a suitable image name.
7. Select the required Resource Group and other image settings.
8. Keep the source VM if you want to continue using it for the lab.
9. Review the configuration.
10. Create the image.
11. Open Images in Azure Portal and verify that the image is available.

An image name used in the earlier workflow was similar to:

```text
ambervm2-image
```

## 5.3 Why Create a VM Image?

- Reuse an existing VM configuration.
- Reduce repeated installation work.
- Deploy multiple VMs with a similar setup.
- Create a standard environment for application deployment.

# TASK 6 — Create a New VM From the Custom Image

## 6.1 Create VM From Image

1. Open Azure Portal.
2. Search for Images.
3. Select the custom image created earlier.
4. Click Create VM.
5. Enter a new VM name.
6. Select an appropriate VM size.
7. Configure the administrator username and SSH authentication.
8. Configure Virtual Network and Subnet.
9. Configure Public IP and NSG rules if required.
10. Click Review + Create.
11. Wait for deployment to complete.

A new VM name used in the earlier walkthrough was similar to:

```text
ambervm3
```

## 6.2 Connect to the New VM

Connect using SSH:

```bash
ssh -i "PATH_TO_KEY.pem" azureuser@NEW_VM_PUBLIC_IP
```

Verify the system:

```bash
whoami
hostname
pwd
```

## 6.3 Verify the Application and Services

Check whether the application files are available:

```bash
ls
```

Check PM2:

```bash
pm2 status
```

Check Nginx:

```bash
sudo systemctl status nginx
```

Test the application using the new VM's Public IP:

```text
http://NEW_VM_PUBLIC_IP
```

**Note:** Verify that the captured image contains the application files and configuration. Confirm that PM2 and Nginx are running and that the application starts successfully. Do not assume that every process is automatically running after a new VM is created.

# 7. Important Concepts

## Git Clone vs VM Image

| Git Clone | VM Image |
|---|---|
| Downloads application source code from GitHub. | Provides a reusable machine template. |
| Contains repository files and Git history. | Contains the captured OS and installed/configured software. |
| Used to obtain application code. | Used to create similar virtual machines. |

## PM2 vs Nginx

| PM2 | Nginx |
|---|---|
| Manages Node.js processes. | Handles incoming web requests. |
| Restarts and monitors applications. | Acts as a web server and reverse proxy. |
| Works with the Node.js application process. | Forwards requests to the application. |

# 8. Errors Encountered and Troubleshooting

| Problem | Possible Reason | Solution |
|---|---|---|
| SSH Permission denied (publickey) | Incorrect username or SSH key. | Verify the username, private key path and matching public key. |
| SSH connection timed out | VM stopped, incorrect Public IP or SSH traffic blocked. | Check VM status, current Public IP and NSG inbound TCP 22 rule. |
| Website shows 502 Bad Gateway | Nginx cannot get a valid response from Node.js. | Check PM2 status, application logs and the configured proxy port. |
| Default Nginx page appears | Reverse proxy configuration may not be active. | Check the active site configuration, run `sudo nginx -t` and reload Nginx. |
| Application stops after SSH session closes | Application was started directly using Node.js. | Use PM2 to manage the application in the background. |
| Application is not available on the new VM | Application files or services may not have been captured or started. | Verify files, PM2, Nginx and network rules on the new VM. |

# 9. Practical Checklist

## Task 1 — Node.js Deployment

- [ ] Git version checked.
- [ ] GitHub repository cloned.
- [ ] Node.js and npm installed.
- [ ] Project dependencies installed.
- [ ] Application started on port 3000.
- [ ] NSG inbound rule configured.

## Task 2 — Second VM

- [ ] Second Ubuntu VM accessed using SSH.
- [ ] Node.js and npm installed.
- [ ] GitHub repository cloned.
- [ ] Project dependencies installed.

## Task 3 — PM2

- [ ] PM2 installed globally.
- [ ] Application started using PM2.
- [ ] PM2 status checked.
- [ ] Application logs checked.
- [ ] PM2 startup configuration saved.

## Task 4 — Nginx

- [ ] Nginx installed.
- [ ] Nginx service status checked.
- [ ] Reverse proxy configuration added.
- [ ] Nginx configuration tested.
- [ ] Nginx reloaded successfully.
- [ ] TCP port 80 allowed in Azure NSG.
- [ ] Application accessed without specifying port 3000.

## Task 5 — VM Image

- [ ] Source VM prepared for image capture.
- [ ] Custom VM image created.
- [ ] Image verified in Azure Portal.

## Task 6 — New VM From Image

- [ ] New VM created using custom image.
- [ ] SSH connection established.
- [ ] Application files verified.
- [ ] PM2 and Nginx status checked.
- [ ] Website tested using the new VM Public IP.

# 10. Final Result

A Node.js application was deployed on Ubuntu Virtual Machines in Microsoft Azure. PM2 was used to manage the application process, Nginx was configured as a reverse proxy, and a custom VM image was created to practise deploying another VM with a reusable configuration.
