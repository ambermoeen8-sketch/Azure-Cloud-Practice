# Azure Virtual Machine Deployment

## 1. Introduction

An Azure Virtual Machine (VM) is an on-demand virtual computer hosted on Microsoft Azure.

It provides computing resources such as CPU, RAM, storage, and networking. We can install an operating system, configure software, and host applications on an Azure VM.

## 2. Practical Objectives

- Create a Virtual Machine using Azure Portal.
- Configure Resource Group and Region.
- Select an operating system and VM size.
- Configure authentication and networking.
- Connect to the Linux VM using SSH.
- Verify the VM connection.

## 3. Prerequisites

- Active Microsoft Azure account.
- Azure Portal access.
- Git Bash installed on Windows.
- SSH key pair for secure authentication.

## 4. Create a Virtual Machine

### Step 1: Open Azure Portal

1. Open https://portal.azure.com
2. Sign in to your Azure account.
3. Search for **Virtual Machines**.
4. Click **Create**.
5. Select **Azure virtual machine**.

### Step 2: Configure Basic Settings

Configure the following options:

| Setting | Description |
|---|---|
| Subscription | Select your Azure subscription |
| Resource Group | Select an existing group or create a new one |
| Virtual Machine Name | Enter a unique VM name |
| Region | Select an available Azure region |
| Image | Choose an operating system such as Ubuntu |
| Size | Select an appropriate VM size |

### Step 3: Configure Administrator Account

1. Select SSH public key authentication.
2. Enter the administrator username.
3. Generate or select an SSH key pair.
4. Download and securely save the private key.

**Important:** Never upload your private SSH key to a public GitHub repository.

### Step 4: Configure Networking

1. Select a Virtual Network.
2. Select a Subnet.
3. Configure a Public IP if external SSH access is required.
4. Configure Network Security Group (NSG) rules.
5. Allow SSH (TCP port 22) only from a trusted source IP where possible.

### Step 5: Review and Create

1. Review all selected configurations.
2. Click **Review + Create**.
3. Wait for Azure validation.
4. Click **Create**.
5. Wait until deployment is complete.

## 5. Connect to the Linux VM Using SSH

After deployment:

1. Open the VM in Azure Portal.
2. Copy its Public IP address.
3. Open Git Bash on Windows.
4. Connect using SSH:

```bash
ssh -i "path-to-private-key.pem" azureuser@PUBLIC_IP
