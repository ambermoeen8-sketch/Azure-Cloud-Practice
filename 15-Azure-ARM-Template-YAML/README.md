# Azure Infrastructure as Code – ARM Template for Virtual Network and Subnets

## 1. Project Overview

In this practical, I explored Infrastructure as Code (IaC) using Azure Resource Manager (ARM) templates.

The objective was to define Azure networking infrastructure through a template instead of manually creating every resource through the Azure Portal.

The planned infrastructure included:

1. One Azure Virtual Network.
2. One Public Subnet.
3. One Private Subnet.
4. One Virtual Machine in the Public Subnet.
5. One Virtual Machine in the Private Subnet.

**Important:** Azure ARM templates use JSON as their native template format. YAML can be used in Azure DevOps pipelines to automate deployments, but it is not the native ARM template format.

## 2. What Is Infrastructure as Code?

Infrastructure as Code (IaC) is the practice of defining and managing cloud infrastructure through configuration files or templates.

Instead of manually creating resources, we describe the required infrastructure in a template and use deployment tools to create those resources.

### Benefits of IaC

- Automation of infrastructure deployment.
- Repeatable configurations.
- Easier resource management.
- Reduced manual configuration errors.
- Consistent infrastructure across environments.

## 3. Understanding Azure ARM Templates

Azure Resource Manager (ARM) is the deployment and management service for Azure resources.

An ARM template describes the resources Azure should create and their configurations.

ARM templates are written in JSON and commonly contain:

| Section | Purpose |
|---|---|
| `$schema` | Defines the template schema |
| `contentVersion` | Specifies the template version |
| `parameters` | Accepts deployment-time values |
| `variables` | Stores reusable values |
| `resources` | Defines Azure resources |
| `outputs` | Returns deployment information |

## 4. Planned Network Architecture

The practical objective was to create a virtual network with two separate subnets.

```text
              Azure Virtual Network
                  amber-vnet
                 10.0.0.0/16
                       |
             +---------+---------+
             |                   |
             v                   v
       Public Subnet        Private Subnet
        10.0.1.0/24          10.0.2.0/24
             |                   |
             v                   v
          Public VM           Private VM
```

### Network Configuration

| Resource | Name | Address Range |
|---|---|---|
| Virtual Network | `amber-vnet` | `10.0.0.0/16` |
| Public Subnet | `PublicSubnet` | `10.0.1.0/24` |
| Private Subnet | `PrivateSubnet` | `10.0.2.0/24` |

## 5. Create the ARM Template File

The initial template file was named:

```text
azure-vnet-vms.json
```

The file was intended to define the Azure networking infrastructure.

The initial template work included the following network configuration:

```json
{
  "virtualNetworkName": "amber-vnet",
  "addressSpace": "10.0.0.0/16",
  "subnets": [
    {
      "name": "PublicSubnet",
      "addressPrefix": "10.0.1.0/24"
    },
    {
      "name": "PrivateSubnet",
      "addressPrefix": "10.0.2.0/24"
    }
  ]
}
```

**Note:** This is a simplified representation of the network configuration, not a complete deployable ARM template. A deployable ARM template requires the appropriate ARM schema, resource types, API versions, and resource properties.

## 6. Understanding Public and Private Subnets

### Public Subnet

A public subnet is intended for resources that need controlled external connectivity.

A VM in this subnet may use a public IP address, subject to its network configuration and security rules.

### Private Subnet

A private subnet is intended for internal resources that should not be directly exposed to the internet.

A VM in this subnet can communicate with other permitted resources through private networking.

**Important:** A subnet is not automatically public or private just because of its name. Actual internet connectivity depends on routing, public IP configuration, NAT, and network security rules.

## 7. Planned Virtual Machine Deployment

The assignment also required creating two Virtual Machines.

| VM | Target Subnet | Purpose |
|---|---|---|
| Public VM | `PublicSubnet` | VM with controlled external connectivity |
| Private VM | `PrivateSubnet` | Internal VM without direct public exposure |

The VM resources require additional ARM template definitions, including:

- Network interfaces.
- Virtual machine configurations.
- Operating system image references.
- Authentication settings.
- Subnet references.
- Public IP configuration where required.

These resources must be defined before the complete infrastructure can be deployed through the template.

## 8. ARM Template Deployment Concept

An ARM template can be deployed through Azure Portal or Azure CLI.

A typical Azure CLI deployment command is:

```bash
az deployment group create \
  --resource-group YOUR_RESOURCE_GROUP \
  --template-file azure-vnet-vms.json
```

**Command explanation:**

| Parameter | Purpose |
|---|---|
| `az deployment group create` | Starts a resource group deployment |
| `--resource-group` | Specifies the target resource group |
| `--template-file` | Specifies the ARM JSON template |

The template must be complete and valid before this deployment command can successfully create all the intended resources.

## 9. What I Learned

Through this practical, I explored:

1. Infrastructure as Code concepts.
2. The purpose of Azure Resource Manager.
3. The structure of ARM templates.
4. Why ARM templates use JSON.
5. How to define a Virtual Network.
6. How to divide a VNet into public and private subnets.
7. The difference between public and private networking.
8. How templates can automate Azure resource deployment.

## 10. Final Verification Checklist

- [x] ARM template practical started.
- [x] Initial JSON template file created.
- [x] Virtual Network configuration defined.
- [x] Public Subnet address range defined.
- [x] Private Subnet address range defined.
- [ ] Complete ARM definitions for both Virtual Machines.
- [ ] Complete template validation.
- [ ] Successful deployment of the full infrastructure.
- [ ] Verification of both Virtual Machines.

## 11. Conclusion

This practical introduced Infrastructure as Code using Azure Resource Manager templates.

It demonstrated how Azure networking resources can be described through a template and prepared for automated deployment.

The next stage is to complete the VM resource definitions, validate the ARM template, and deploy the complete infrastructure.

**Technology:** Microsoft Azure, Azure Resource Manager, JSON, Virtual Networks, Subnets, Azure Virtual Machines.
