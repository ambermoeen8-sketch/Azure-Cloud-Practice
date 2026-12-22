# Azure 3-VNet Transitive Routing
## Hub-and-Spoke Style Connectivity Using a Linux Router VM

**Lab Outcome:** Configured a central router VM in `vnet2` and User Defined Routes (UDRs) so private workloads in `vnet1` and `vnet3` could communicate through it. Bidirectional ping tests were successful.

---

## 1. Lab Overview

In this lab, three separate Azure Virtual Networks (VNets) were connected using a hub-and-spoke style network design.

- `vnet2` acted as the central network (Hub).
- `vnet1` acted as the first Spoke.
- `vnet3` acted as the second Spoke.
- An existing Ubuntu VM named `virtualmachine2` was configured as a router / Network Virtual Appliance (NVA).

Azure VNet peering connects two VNets, but peering is non-transitive by default. For example, peering `vnet1` with `vnet2` and `vnet2` with `vnet3` does not automatically allow `vnet1` to communicate with `vnet3`.

To achieve communication between the spoke networks, a routing device, IP forwarding, forwarded-traffic permissions, and User Defined Routes were configured.

### Lab Objectives

- Create and peer three VNets with non-overlapping address spaces.
- Reuse the existing VM in `vnet2` as a central router.
- Enable IP forwarding at Azure NIC and Ubuntu operating-system levels.
- Allow forwarded traffic in the relevant VNet peering configurations.
- Create and associate route tables with private subnets.
- Verify connectivity in both directions.

## 2. Network Topology and IP Address Plan

### 2.1 VNet Address Plan

| VNet | Address Space | Subnet | Subnet Range | Purpose |
|---|---|---|---|---|
| vnet1 | 10.0.0.0/16 | public | 10.0.1.0/24 | Public subnet |
| vnet1 | 10.0.0.0/16 | private | 10.0.2.0/24 | Private workload subnet |
| vnet1 | 10.0.0.0/16 | AzureBastionSubnet | 10.0.4.0/26 | Azure Bastion |
| vnet2 | 10.1.0.0/16 | public | 10.1.1.0/24 | Public subnet |
| vnet2 | 10.1.0.0/16 | private | 10.1.2.0/24 | Router VM subnet |
| vnet3 | 10.2.0.0/16 | public | 10.2.1.0/24 | Public subnet |
| vnet3 | 10.2.0.0/16 | private | 10.2.2.0/24 | Private test VM subnet |

### 2.2 Important VM Addresses

| VM / Device | VNet / Subnet | Private IP | Role |
|---|---|---|---|
| vnet1 VM | vnet1 / private | 10.0.2.4 | Source-side test VM |
| virtualmachine2 | vnet2 / private | 10.1.2.4 | Central router / NVA |
| vm-vnet3 | vnet3 / private | 10.2.2.4 | Destination-side test VM |

### 2.3 Traffic Flow

Forward direction:

```text
vnet1 VM
10.0.2.4
    |
    v
virtualmachine2 (Router)
10.1.2.4
    |
    v
vm-vnet3
10.2.2.4
```

Return traffic follows the reverse routed path through the same router.

## 3. Core Concepts Explained

### 3.1 Virtual Network (VNet)

An Azure Virtual Network is a private network boundary in Azure.

It allows Azure resources such as virtual machines to communicate using private IP addresses.

Each VNet in this lab had its own non-overlapping address space.

### 3.2 VNet Peering

VNet peering creates a private connection between two Azure VNets using the Microsoft backbone network.

The lab used:

- Peering between `vnet1` and `vnet2`.
- Peering between `vnet2` and `vnet3`.

**Important:** VNet peering is non-transitive by default. Connecting two VNets to a common third VNet does not automatically create connectivity between the outer VNets.

A router/NVA and explicit routes are required for this lab design.

### 3.3 IP Forwarding

IP forwarding allows a machine to receive packets that are intended for another network and forward them toward their destination.

IP forwarding was enabled in two places:

1. **Azure NIC setting:** Allows the Azure network interface to forward packets that are not addressed only to the VM itself.
2. **Ubuntu operating-system setting:** Enables the Linux kernel to forward packets between networks.

Enable IP forwarding immediately:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

Make the setting persistent across reboots:

```bash
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-router.conf
sudo sysctl --system
```

Verify:

```bash
cat /proc/sys/net/ipv4/ip_forward
```

Expected output:

```text
1
```

In Linux:
- `1` means IP forwarding is enabled.
- `0` means IP forwarding is disabled.

### 3.4 Allow Forwarded Traffic in Peering

The peering option that allows a VNet to receive forwarded traffic from a remote VNet permits traffic forwarded by a network virtual appliance.

The relevant receive-forwarded-traffic settings were enabled on the `vnet1` ↔ `vnet2` and `vnet2` ↔ `vnet3` peering configurations.

Do not confuse these options:

| Peering Option | Purpose |
|---|---|
| Allow access | Allows ordinary VNet-to-VNet communication |
| Allow forwarded traffic | Allows traffic forwarded by a router/NVA |
| Allow gateway transit | Allows a remote gateway to be shared |
| Use remote gateway | Uses a remote VNet gateway |

Gateway transit and remote gateway options were not needed for this NVA-based lab.

### 3.5 User Defined Route (UDR)

A User Defined Route is a custom route in an Azure route table.

It specifies:
- Destination network prefix.
- Next hop type.
- Next hop address.

In this lab, the next hop type was **Virtual appliance**, and the next hop IP was the router VM's private IP:

```text
10.1.2.4
```

The destination prefixes used the full remote VNet address spaces (`/16`). Each route table was associated with the corresponding private workload subnet.

## 4. Lab Implementation — Step by Step

### Step 1 — Create or Prepare Three VNets

The three VNets were configured with separate address spaces:

| VNet | Address Space |
|---|---|
| vnet1 | 10.0.0.0/16 |
| vnet2 | 10.1.0.0/16 |
| vnet3 | 10.2.0.0/16 |

The address spaces do not overlap. Non-overlapping ranges are important for routing between VNets.

### Step 2 — Create VNet Peerings

Create the following peerings in both directions:

1. Open `vnet1` in Azure Portal.
2. Open **Peerings**.
3. Select **Add** and configure the connection to `vnet2`.
4. Configure the corresponding peering from `vnet2` to `vnet1`.
5. Repeat the process between `vnet2` and `vnet3`.
6. Verify that the peering status is **Connected**.

The intended topology:

```text
vnet1  <---- peering ---->  vnet2  <---- peering ---->  vnet3
```

### Step 3 — Enable Forwarded Traffic in Peering Settings

Open the relevant peering configurations and enable the option that allows the local VNet to receive forwarded traffic from the remote VNet.

The relevant settings included:

- Allow `vnet1` to receive forwarded traffic from `vnet2`.
- Allow `vnet2` to receive forwarded traffic from `vnet1`.
- Allow `vnet3` to receive forwarded traffic from `vnet2`.

Check the corresponding receive-forwarded-traffic setting on each peering side involved in the routed path.

Gateway transit and route-server options were not required for this lab.

### Step 4 — Configure Existing vnet2 VM as Router

The existing Ubuntu VM `virtualmachine2` was reused as the central router.

Its private IP address was:

```text
10.1.2.4
```

No additional router VM was created.

#### A. Enable IP Forwarding on Azure NIC

1. Open `virtualmachine2` in Azure Portal.
2. Open **Networking**.
3. Select the attached network interface (NIC).
4. Open IP configurations or the IP forwarding setting.
5. Enable **IP forwarding**.
6. Save the configuration.

#### B. Enable IP Forwarding Inside Ubuntu

Connect to `virtualmachine2` and run:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

#### C. Make IP Forwarding Persistent

```bash
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-router.conf
sudo sysctl --system
cat /proc/sys/net/ipv4/ip_forward
```

Expected verification output:

```text
net.ipv4.ip_forward = 1
1
```

### Step 5 — Create Route Table for vnet1

A route table named `rt-vnet1` was created in the same region as `vnet1`.

Add a route with these values:

| Field | Value |
|---|---|
| Route name | to-vnet3 |
| Destination type | IP Addresses |
| Destination address prefix | 10.2.0.0/16 |
| Next hop type | Virtual appliance |
| Next hop address | 10.1.2.4 |

Associate the route table with:

| Field | Value |
|---|---|
| VNet | vnet1 |
| Subnet | private |
| Subnet range | 10.0.2.0/24 |

This route directs traffic destined for `vnet3` through the central router VM.

### Step 6 — Create Route Table for vnet3

A route table named `rt-vnet3` was created in the same region as `vnet3`.

Add a route with these values:

| Field | Value |
|---|---|
| Route name | to-vnet1 |
| Destination type | IP Addresses |
| Destination address prefix | 10.0.0.0/16 |
| Next hop type | Virtual appliance |
| Next hop address | 10.1.2.4 |

Associate the route table with:

| Field | Value |
|---|---|
| VNet | vnet3 |
| Subnet | private |
| Subnet range | 10.2.2.0/24 |

This route provides the return direction through the same router VM.

### Step 7 — Create Test VM in vnet3

A test VM named `vm-vnet3` was created in the private subnet of `vnet3`.

| Setting | Value |
|---|---|
| VM name | vm-vnet3 |
| VNet | vnet3 |
| Subnet | private |
| Subnet range | 10.2.2.0/24 |
| Private IP | 10.2.2.4 |
| Public IP | None |

No public IP was assigned because the purpose was private network connectivity testing.

## 5. Connectivity Testing and Results

### Test 1 — From vnet1 VM to vnet3 VM

Run the following command from the private VM in `vnet1`:

```bash
ping -c 4 10.2.2.4
```

Observed result:

```text
4 packets transmitted, 4 received, 0% packet loss
```

This confirmed that the source VM (`10.0.2.4`) could reach the destination VM (`10.2.2.4`) through the configured routed path.

### Test 2 — From vnet3 VM to vnet1 VM

Run the reverse-direction test from `vm-vnet3`:

```bash
ping -c 4 10.0.2.4
```

The reverse-direction ping was also successful, as confirmed during the lab.

### Overall Result

Private connectivity between the test VMs in `vnet1` and `vnet3` was successfully verified in both directions.

## 6. Why Each Configuration Was Necessary

| Component | What It Does | Why It Was Needed |
|---|---|---|
| VNet peering | Connects two VNets privately | Provides the underlying VNet links |
| Forwarded traffic setting | Allows peering to accept traffic forwarded by a remote NVA | Permits routed packets across peering |
| Azure NIC IP forwarding | Allows the NIC to forward packets | Enables the NIC to function as a router interface |
| Linux IP forwarding | Allows Ubuntu to forward packets | Makes the operating system route packets onward |
| Route table / UDR | Defines destination prefixes and next hops | Directs spoke-to-spoke traffic to the router VM |
| Private test VM in vnet3 | Provides a destination endpoint | Allows end-to-end connectivity testing |

## 7. Troubleshooting Notes

If a future ping test fails, check these items in order:

1. Confirm both VNet peerings show **Connected**.
2. Confirm the relevant receive-forwarded-traffic settings are enabled on the required peering sides.
3. Confirm IP forwarding is enabled on the Azure NIC of `virtualmachine2`.
4. On the router VM, run:

   ```bash
   cat /proc/sys/net/ipv4/ip_forward
   ```

   Expected output: `1`.

5. Confirm `rt-vnet1` contains:

   ```text
   10.2.0.0/16 → Virtual appliance → 10.1.2.4
   ```

6. Confirm `rt-vnet3` contains:

   ```text
   10.0.0.0/16 → Virtual appliance → 10.1.2.4
   ```

7. Confirm `rt-vnet1` is associated with the `vnet1` private subnet.
8. Confirm `rt-vnet3` is associated with the `vnet3` private subnet.
9. Check effective routes on the VM network interfaces in Azure Portal.
10. Check Linux firewall rules (`iptables`, `nftables`, or `ufw`) on the router and test VMs.

**Useful diagnostic command:**

```bash
ip route
```

This displays the guest operating system's routing table.

Important: Azure User Defined Routes are enforced by the Azure network fabric and may not appear in the VM's Linux `ip route` output. Use the NIC's **Effective routes** view in Azure Portal to inspect Azure-applied routes.

ICMP/ping may be blocked by a firewall even when some TCP connectivity works.

## 8. Important Learning Points / Interview Questions

**Q1. What is VNet peering?**

A private connection between two Azure VNets over the Microsoft backbone network.

**Q2. Why is VNet peering non-transitive by default?**

Because connecting one VNet to a second VNet and the second to a third does not automatically create a route between the first and third VNets.

**Q3. What is an NVA?**

A Network Virtual Appliance is a virtual machine or appliance that performs network functions such as routing, firewalling, or traffic inspection.

**Q4. Why did we use vnet2 as the hub?**

It contains the router VM that forwards traffic between the two spoke VNets.

**Q5. What is IP forwarding?**

The ability of a system to pass packets onward when they are destined for another network or host.

**Q6. Why enable IP forwarding in both Azure and Ubuntu?**

Azure NIC forwarding must be allowed by the platform, and the Linux kernel must also be configured to forward packets.

**Q7. What is a UDR?**

A User Defined Route is a custom route in an Azure route table that specifies a destination prefix and next hop.

**Q8. What does Virtual appliance mean as a next hop?**

It tells Azure to send matching traffic to a network appliance/router identified by its private IP address.

**Q9. Why did we use 10.1.2.4 instead of 10.1.2.0?**

`10.1.2.0/24` is the subnet network range, while `10.1.2.4` is the actual private IP assigned to the router VM.

**Q10. What does 0% packet loss mean?**

All four ping requests received replies; no packets were lost during that test.

## 9. Project Description for CV / LinkedIn

**Project Title:** Azure Hub-and-Spoke Network with Transitive Routing Using a Linux Router VM

Designed and implemented private connectivity between three Azure VNets using VNet peering, a Linux-based router/NVA, IP forwarding, and User Defined Route tables. Configured forwarded-traffic settings and routed private subnet traffic through a central VM in the hub VNet. Verified bidirectional connectivity between spoke VMs using ICMP ping tests.

## 10. Final Lab Checklist

- [x] Three non-overlapping VNets configured: `vnet1`, `vnet2`, and `vnet3`.
- [x] Peerings established: `vnet1` ↔ `vnet2` and `vnet2` ↔ `vnet3`.
- [x] Forwarded traffic settings configured on relevant peering sides.
- [x] Existing `virtualmachine2` reused as router in `vnet2`.
- [x] Azure NIC IP forwarding enabled on `virtualmachine2`.
- [x] Ubuntu IP forwarding enabled and made persistent.
- [x] `rt-vnet1` route created and associated with `vnet1` private subnet.
- [x] `rt-vnet3` route created and associated with `vnet3` private subnet.
- [x] `vm-vnet3` created in `vnet3` private subnet without a public IP.
- [x] Ping from `vnet1` VM to `vnet3` VM successful.
- [x] Reverse ping from `vnet3` VM to `vnet1` VM successful.

---

## Conclusion

In this lab, I learned how to implement hub-and-spoke style connectivity between three Azure VNets using a Linux router VM.

I configured VNet peerings, forwarded-traffic permissions, IP forwarding, and User Defined Routes. Finally, I successfully tested private communication between the two spoke networks in both directions.

This practical demonstrates how network routing and a Network Virtual Appliance can provide connectivity between Azure VNets when default peering behavior is non-transitive.

**End of Lab Documentation**
