# Azure Three-Tier Architecture Deployment

## 1. Project Overview

In this practical, I worked on deploying a Three-Tier Architecture using Microsoft Azure Virtual Machines.

A three-tier architecture separates an application into three independent layers:

1. **Web Tier:** Handles user requests and provides the web interface.
2. **Application Tier:** Handles application logic and processes requests.
3. **Database Tier:** Stores and manages application data.

The objective was to understand how different application components communicate with each other in a cloud environment.

## 2. Architecture Overview

The architecture consists of three separate virtual machines.

```text
                 Internet
                    |
                    |
                    v
          +-------------------+
          |      WEB TIER     |
          |      Web VM       |
          +-------------------+
                    |
                    | Application Requests
                    v
          +-------------------+
          |  APPLICATION TIER |
          |       App VM      |
          +-------------------+
                    |
                    | Database Queries
                    v
          +-------------------+
          |    DATABASE TIER  |
          |    Database VM    |
          +-------------------+
                    |
                    v
              Stored Data
```

Each tier performs a separate responsibility, making the application easier to manage, secure, and scale.

## 3. Azure Resources Used

| Component | Description |
|---|---|
| Cloud Provider | Microsoft Azure |
| Compute Service | Azure Virtual Machines |
| Web Layer | Web VM |
| Application Layer | Application VM |
| Database Layer | Database VM |
| Operating System | Linux / Ubuntu |
| Networking | Azure Virtual Network |
| Network Security | Network Security Groups |
| Access Method | SSH |

**Note:** Web VM, Application VM, and Database VM are the logical names used in this documentation to identify each tier. They do not represent verified Azure resource names.

## 4. Understanding the Three Tiers

### 4.1 Web Tier

The Web Tier is the entry point of the application.

Responsibilities:

- Receives requests from users.
- Provides the web interface.
- Forwards application requests to the Application Tier.
- Returns responses to users.

The Web Tier is the layer that communicates with external users.

### 4.2 Application Tier

The Application Tier contains the application's processing logic.

Responsibilities:

- Receives requests from the Web Tier.
- Processes user requests.
- Performs application operations.
- Communicates with the Database Tier.
- Returns processed results.

The Application Tier separates business logic from the web interface.

### 4.3 Database Tier

The Database Tier is responsible for storing application information.

Responsibilities:

- Stores application records.
- Manages database operations.
- Processes database queries.
- Returns requested data to the Application Tier.

The database should not be directly accessible to ordinary internet users.

## 5. Deploying Virtual Machines in Azure

### Step 1: Open Azure Portal

1. Open the Microsoft Azure Portal.
2. Search for **Virtual Machines**.
3. Select Virtual Machines.
4. Click **Create**.
5. Select Azure Virtual Machine.

### Step 2: Create the Web VM

Configure the virtual machine for the Web Tier.

Important configuration areas:

- Subscription
- Resource Group
- Virtual Machine Name
- Region
- Ubuntu/Linux Image
- VM Size
- Authentication Type
- Networking

The Web VM is responsible for receiving external web requests.

### Step 3: Create the Application VM

Create another virtual machine for the Application Tier.

Configure its operating system, VM size, authentication, and networking.

The Application VM is responsible for processing requests received from the Web Tier.

### Step 4: Create the Database VM

Create a third virtual machine for the Database Tier.

Configure its operating system, VM size, authentication, and networking.

The Database VM is responsible for hosting the database layer.

**Important:** Keep database access restricted to the Application Tier wherever possible.

## 6. Network Communication Between Tiers

Communication between the three tiers is an important part of the architecture.

The expected communication flow is:

```text
User
 |
 | HTTP/HTTPS
 v
Web VM
 |
 | Application Traffic
 v
Application VM
 |
 | Database Traffic
 v
Database VM
```

Each tier should communicate only with the required layer.

### Network Security Groups

Network Security Groups (NSGs) control inbound and outbound network traffic.

A typical security design is:

| Tier | Required Access | Purpose |
|---|---|---|
| Web VM | HTTP/HTTPS | Receive web requests |
| Application VM | Application traffic from Web VM | Process requests |
| Database VM | Database traffic from Application VM | Store and retrieve data |
| Management | SSH from trusted IP | Administrative access |

**Security Principle:** Avoid exposing database services directly to the public internet.

The exact ports and source IP ranges should match the software and network configuration used in the deployment.

## 7. Understanding Private and Public IP Addresses

Azure Virtual Machines can have public and private IP addresses.

### Public IP Address

A public IP allows communication with a virtual machine from outside its virtual network, subject to network security rules.

### Private IP Address

A private IP is used for communication between resources inside a virtual network or connected networks.

For a three-tier architecture:

- The Web Tier may require public access.
- The Application Tier should preferably communicate through private networking.
- The Database Tier should preferably use private networking.

This reduces unnecessary exposure of internal application components.

## 8. Testing the Architecture

After deploying the three virtual machines, the communication between the tiers should be tested.

### Web Tier Testing

Verify that the Web VM is reachable through its configured web service.

### Application Tier Testing

Verify that the Application VM can receive requests from the Web Tier.

### Database Tier Testing

Verify that the Database VM can receive database connections from the Application Tier.

### End-to-End Testing

The final objective is to verify the complete request flow:

1. A user sends a request.
2. The Web Tier receives the request.
3. The Application Tier processes it.
4. The Database Tier provides the required data.
5. The response returns to the user.

## 9. Errors Encountered and Troubleshooting

### Error 1: Azure VM Deployment Quota

**Problem:** Azure returned an error indicating that the operation would exceed the approved quota for the selected VM family or region.

**Possible reason:** The subscription did not have sufficient approved vCPU quota.

**Troubleshooting:**

- Check the subscription's regional vCPU quota.
- Review the selected VM family.
- Select an eligible VM size or region.
- Request a quota increase when necessary.

### Error 2: SSH Connection Timeout

**Problem:** An SSH connection attempt returned:

```text
ssh: connect to host 20.239.193.203 port 22: Connection timed out
```

**Possible causes:**

- SSH inbound traffic was blocked.
- The VM was not running.
- The NSG did not allow TCP port 22.
- The public IP or network configuration was incorrect.

**Troubleshooting:**

1. Verify that the VM is running.
2. Check its public IP address.
3. Open the VM's Networking settings.
4. Verify the inbound SSH rule.
5. Allow TCP port 22 only from a trusted source IP.
6. Retry the SSH connection.

## 10. Why Three-Tier Architecture Is Important

Three-tier architecture is widely used in real-world cloud applications.

Its benefits include:

- **Separation of Responsibilities:** Each tier performs a specific task.
- **Security:** Database and application layers can remain private.
- **Scalability:** Individual tiers can be scaled independently.
- **Maintainability:** Changes in one layer can be managed separately.
- **Reliability:** Separate layers make troubleshooting easier.

## 11. What I Learned

Through this practical, I learned:

1. The concept of three-tier architecture.
2. How to create multiple Azure Virtual Machines.
3. The responsibilities of Web, Application, and Database tiers.
4. How virtual machines communicate through networking.
5. The purpose of public and private IP addresses.
6. How Network Security Groups control network traffic.
7. Why database access should be restricted.
8. How to troubleshoot VM quota and SSH connectivity issues.

## 12. Final Verification Checklist

- [x] Three-tier architecture planned.
- [x] Web VM created.
- [x] Application VM created.
- [x] Database VM created.
- [x] Azure VM networking configured as part of the practical.
- [x] VM deployment and SSH connectivity issues investigated.

## 13. Conclusion

This practical provided an understanding of deploying a three-tier architecture using Azure Virtual Machines.

Separating the Web, Application, and Database layers helps create a structured cloud environment with better security, scalability, and maintainability.

**Project:** Azure Three-Tier Architecture Deployment

**Platform:** Microsoft Azure

**Main Services:** Azure Virtual Machines, Virtual Networking, Network Security Groups, SSH.
