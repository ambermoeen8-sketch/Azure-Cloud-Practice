# Task 4 — Azure Load Balancer and Virtual Machine Scale Set (VMSS)

## 4.1 Objective

The objective of this practical is to understand how Azure Load Balancer distributes incoming network traffic across multiple Virtual Machines and how Virtual Machine Scale Sets (VMSS) help manage groups of similar VMs.

A single VM can become overloaded or unavailable. By using multiple backend VMs, an application can continue serving traffic when one backend becomes unhealthy, provided another healthy backend is available.

## 4.2 Prepare Two Azure Virtual Machines

### Step 1: Create or select two Ubuntu VMs

In Azure Portal:

1. Search for **Virtual Machines**.
2. Create two Ubuntu VMs or select two existing VMs.
3. Place them in a suitable virtual network and region for the lab.
4. Ensure both VMs can communicate with the required network resources.

### Step 2: Deploy the same application on both VMs

Install and configure the same web application on both machines.

For this practical, Nginx can serve the website on port `80`.

Check Nginx:

```bash
sudo systemctl status nginx
```

If Nginx is not installed:

```bash
sudo apt update
sudo apt install nginx -y
```

### Step 3: Add a different page marker to each VM

To identify which VM responds to a request, configure different test pages.

On VM 1:

```bash
echo "<h1>Response from VM 1</h1>" | sudo tee /var/www/html/index.html
```

On VM 2:

```bash
echo "<h1>Response from VM 2</h1>" | sudo tee /var/www/html/index.html
```

These different page messages help verify which backend is responding.

### Step 4: Record private IP addresses

Open each VM in Azure Portal and check its private IP address under Networking.

Example values only:

| Virtual Machine | Example Private IP |
|---|---|
| VM 1 | 172.16.0.4 |
| VM 2 | 172.16.0.5 |

Use the actual private IP addresses assigned to your VMs.

### Step 5: Configure Network Security Groups

Ensure the required inbound traffic is allowed.

For a public Load Balancer setup:

- Allow the required HTTP traffic to the backend VMs.
- Restrict backend access to the required sources where possible.
- Keep administrative access such as SSH restricted to trusted sources.

The exact NSG configuration depends on the Load Balancer design and lab requirements.

## 4.3 Create an Azure Load Balancer

### Step 1: Open Load Balancers

1. Open Azure Portal.
2. Search for **Load balancers**.
3. Click **Create**.

### Step 2: Configure basic settings

Select the appropriate:

- Subscription
- Resource Group
- Load Balancer name
- Region
- SKU
- Type

For this lab, a **Public Load Balancer** is used so the website can be accessed from the internet.

### Step 3: Configure the frontend IP

1. Open the Frontend IP configuration section.
2. Add a frontend IP configuration.
3. Select or create a suitable Public IP.
4. Save the configuration.

The frontend IP is the address that users access in their browsers.

### Step 4: Create a backend pool

1. Open the Backend pools section.
2. Click **Add**.
3. Enter a backend pool name.
4. Select the appropriate virtual network.
5. Add the two VM network interfaces or IP configurations, depending on the backend pool configuration.
6. Save the backend pool.

The backend pool contains the VMs that can receive forwarded traffic.

### Step 5: Create a health probe

1. Open the Load Balancer resource.
2. Go to **Settings → Health probes**.
3. Click **Add**.
4. Enter a probe name.
5. Select TCP as the protocol.
6. Set the port to `80`.
7. Configure the remaining probe settings according to the lab requirements.
8. Save.

A TCP probe on port 80 checks whether the backend is accepting connections on that port.

### Step 6: Create a load-balancing rule

1. Open **Settings → Load balancing rules**.
2. Click **Add**.
3. Select the frontend IP configuration.
4. Select the backend pool.
5. Select the health probe.
6. Set protocol to TCP.
7. Set frontend port to `80`.
8. Set backend port to `80`.
9. Save the rule.

The rule connects incoming traffic on the frontend port to the selected backend pool.

## 4.4 Understand Load Balancer Components

| Component | Meaning |
|---|---|
| Frontend IP | Public or private IP address where clients send traffic. |
| Backend pool | Collection of VM network interfaces or IP configurations that can receive traffic. |
| Health probe | Checks whether a backend is responding on the configured protocol and port. |
| Load-balancing rule | Defines how traffic is forwarded from the frontend to the backend pool. |
| Inbound NAT rule | Maps a frontend port to a specific VM and port, often for individual VM access. |
| Outbound rule | Defines outbound connectivity for backend instances when configured. |

**Important:** An inbound NAT rule is different from a load-balancing rule. A NAT rule maps traffic to a specific backend, whereas a load-balancing rule distributes traffic across eligible backends.

## 4.5 Understand Health Probes

A health probe checks whether a backend VM is responding on the configured protocol and port.

For example:

- Probe protocol: TCP
- Probe port: 80
- Backend service: Nginx

If a backend fails the health probe, Azure Load Balancer marks it unhealthy and stops assigning new flows to it.

A health probe does not install Nginx, repair a VM or restart an application. It only checks the configured endpoint.

## 4.6 Test the Azure Load Balancer

### Step 1: Check backend health

Open the Load Balancer resource and inspect the backend pool and health probe status.

Confirm that both backend VMs are healthy.

### Step 2: Open the frontend public IP

Copy the Load Balancer frontend public IP.

Open it in a browser:

```text
http://LOAD_BALANCER_PUBLIC_IP
```

Replace the placeholder with the actual frontend public IP.

### Step 3: Identify the responding VM

The browser should display the test page configured on the backend VM.

For example:

- Response from VM 1
- Response from VM 2

Do not expect every browser refresh to alternate exactly between VM 1 and VM 2. Azure Load Balancer distributes network flows, not necessarily each refresh in strict round-robin order.

### Step 4: Perform a health probe test

If safe for the lab:

1. Stop Nginx on one test VM.
2. Wait for the health probe to detect the failure.
3. Check the backend health status.
4. Verify that the other healthy VM can continue serving traffic.
5. Start Nginx again.

On the test VM:

```bash
sudo systemctl stop nginx
```

After testing:

```bash
sudo systemctl start nginx
```

Only perform this test when it is safe to interrupt that VM.

## 4.7 What is a Virtual Machine Scale Set (VMSS)?

Azure Virtual Machine Scale Sets allow you to deploy and manage a group of similar virtual machines.

VMSS helps manage multiple VM instances and supports scaling based on demand or manual configuration.

### Benefits of VMSS

- Manage multiple VM instances together.
- Increase or decrease the number of instances.
- Support automatic scaling.
- Integrate with Azure Load Balancer.
- Improve application capacity and availability when configured correctly.

### VMSS Configuration

| Setting | Meaning |
|---|---|
| Minimum | Lowest number of instances the scale set should maintain. |
| Maximum | Highest number of instances the scale set is allowed to create. |
| Default or desired capacity | Initial or target instance count, depending on the configuration. |
| Scale out | Increase the number of VM instances. |
| Scale in | Decrease the number of VM instances. |

### Example

Suppose the configuration is:

- Minimum instances: 1
- Default capacity: 2
- Maximum instances: 4

The scale set can operate with at least one instance, start with two instances and scale up to four, according to its configuration and scaling rules.

These are example values. Use the settings assigned by your instructor for the actual lab.

## 4.8 Why Did VMSS Instances Appear in the Backend Pool?

When a VM Scale Set is integrated with an Azure Load Balancer, its instances can be associated with the Load Balancer's backend pool.

This allows the Load Balancer to distribute incoming traffic across eligible VMSS instances.

For example, the backend pool may contain:

- Individual VM instances.
- VM Scale Set instances.

The exact backend pool configuration depends on the networking mode and integration used during VMSS setup.

## 4.9 Common Errors and Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| Public IP quota error | Subscription reached its available Public IP quota. | Check existing unused IP resources and quota details. Reuse a suitable IP or request a quota increase. |
| Health probe option not visible | Probe creation may be available after the Load Balancer is created. | Open Load Balancer → Settings → Health probes → Add. |
| Website connection timeout | Incorrect frontend IP, NSG rule, backend pool, probe or service configuration. | Check frontend IP, backend membership, probe status, ports, NSG rules and Nginx status. |
| 502 Bad Gateway | Nginx cannot get a valid response from its upstream Node.js application. | Check PM2 status, application port, logs and Nginx `proxy_pass`. |
| Backend VM has no public IP | Backend VM is designed to receive traffic through its private IP. | Access the website using the Load Balancer frontend public IP. Use an approved private administration method for SSH. |
| One backend is unhealthy | The service is stopped or the health probe cannot reach the configured port. | Check the service, private network connectivity, NSG rules and probe configuration. |

### Important: Public IP Quota Error

During the lab, a Public IP quota error may appear if the subscription has reached its allowed resource limit.

Before deleting any resource:

1. Check which Public IP resources are currently in use.
2. Identify confirmed-unused lab resources.
3. Reuse an existing suitable Public IP if possible.
4. Request a quota increase if required.

Never delete a Public IP attached to an active resource without checking its dependencies.

## 4.10 Load Balancer vs VM Scale Set

| Feature | Azure Load Balancer | VM Scale Set |
|---|---|---|
| Main purpose | Distributes incoming network traffic. | Manages a group of virtual machines. |
| Traffic distribution | Yes | Not its primary function. |
| Instance management | Uses configured backend resources. | Manages VM instances. |
| Scaling | Does not create additional VMs by itself. | Supports manual and automatic scaling. |
| Integration | Can use VMSS instances in a backend pool. | Can integrate with Azure Load Balancer. |

## 4.11 Verification Checklist

- [ ] Created or selected two Ubuntu VMs.
- [ ] Deployed the same web application on both VMs.
- [ ] Added different page markers to identify each backend.
- [ ] Recorded both private IP addresses.
- [ ] Configured the required NSG rules.
- [ ] Created an Azure Public Load Balancer.
- [ ] Configured the frontend IP.
- [ ] Created a backend pool.
- [ ] Added both VM backends.
- [ ] Created a health probe.
- [ ] Created a load-balancing rule.
- [ ] Confirmed backend health.
- [ ] Tested the website using the Load Balancer frontend IP.
- [ ] Explored VMSS and its scaling configuration.
- [ ] Understood how VMSS instances integrate with a backend pool.

## 4.12 Final Result

Successfully explored Azure Load Balancer configuration, backend pools, frontend IPs, health probes and load-balancing rules.

Also learned how Virtual Machine Scale Sets manage multiple VM instances and how they can integrate with Azure Load Balancer to support scalable application hosting.

This practical demonstrates the basic concepts of traffic distribution, backend health monitoring, VM management and cloud scalability.
