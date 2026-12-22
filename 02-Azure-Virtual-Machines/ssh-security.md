# Azure VM SSH Security — Restrict Access to Current Public IP

## 1. Objective

The objective of this practical is to secure an Azure Virtual Machine by restricting SSH access to a trusted public IP address.

SSH (Secure Shell) uses TCP port `22` by default. Allowing SSH from `Any (0.0.0.0/0)` exposes the SSH service to the entire internet.

For better security, we configure the Network Security Group (NSG) to allow SSH connections only from the current public IP address.

## 2. Why Restrict SSH Access?

| Configuration | Meaning |
|---|---|
| Any (0.0.0.0/0) | Allows connections from all IPv4 addresses. |
| Specific IP (/32) | Allows connections from one specific IPv4 address. |
| TCP 22 | Default SSH port. |

Restricting SSH access reduces unnecessary exposure and helps protect Linux VMs from unauthorized connection attempts.

## 3. Find Your Current Public IP Address

1. Open a trusted public IP-check service in your browser.
2. Find your current public IPv4 address.
3. Copy the address.

Example:

```text
203.0.113.25
```

This is an example IP address. Use your own current public IP.

For a single IPv4 address, add `/32` to the end.

Example:

```text
203.0.113.25/32
```

## 4. Configure the Azure Network Security Group

### Step 1: Open Your Virtual Machine

1. Sign in to Azure Portal.
2. Open **Virtual Machines**.
3. Select your Ubuntu VM.

### Step 2: Open Networking

1. Select **Networking**.
2. Open the attached Network Security Group.
3. Go to **Inbound security rules**.

### Step 3: Edit the SSH Rule

Edit the existing SSH rule or create a new inbound rule with these settings:

| Setting | Value |
|---|---|
| Source | IP Addresses |
| Source IP addresses | YOUR_PUBLIC_IP/32 |
| Source port ranges | * |
| Destination | Any or the appropriate VM destination |
| Service | SSH |
| Destination port ranges | 22 |
| Protocol | TCP |
| Action | Allow |
| Priority | Appropriate available priority |
| Name | Allow-SSH-MyIP |

Replace `YOUR_PUBLIC_IP` with your actual public IPv4 address.

### Step 4: Save the Rule

Click **Add** or **Save** to apply the NSG configuration.

**Important:** Azure NSG rules use priority values. A lower number has higher priority. Check for conflicting rules before saving.

## 5. Test SSH Connectivity

Keep your existing SSH session open while testing the updated rule.

Open a second Git Bash terminal and connect using:

```bash
ssh -i "PATH_TO_PRIVATE_KEY.pem" azureuser@VM_PUBLIC_IP
```

Replace the placeholders with your actual private key path and VM public IP.

If the new connection works, the SSH rule is configured correctly for your current network.

## 6. Important Security Considerations

- Never allow SSH from the entire internet unless there is a specific justified requirement.
- Use a trusted public IP address.
- Keep SSH private keys secure.
- Do not upload private keys to GitHub.
- If your ISP changes your public IP, update the NSG rule.
- Keep an existing session open while testing a new SSH rule to reduce lockout risk.
- Use Azure Bastion or another approved private administration method where appropriate.

## 7. Common Problem: SSH Connection Timeout

**Possible causes:**

- Public IP address changed.
- NSG allows the wrong source IP.
- An NSG rule with higher priority blocks the connection.
- SSH service is not running.
- Network connectivity is unavailable.

**Troubleshooting:**

1. Check your current public IP again.
2. Verify the NSG inbound SSH rule.
3. Check the rule priority.
4. Confirm the VM is running.
5. Verify SSH service status if you have another way to access the VM.

## 8. Verification Checklist
