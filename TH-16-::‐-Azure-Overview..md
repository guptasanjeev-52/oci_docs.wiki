# Microsoft Azure

## Microsoft Azure is a cloud computing platform provided by Microsoft. It allows users and organizations to create, deploy, manage applications, store data, and build networks using Microsoft's global data centers.

With Azure, we don't need to purchase or maintain physical servers. We can use cloud resources whenever required and pay according to usage.

## Main Benefits of Azure::-

- Scalability ::- Increase or decrease resources as needed.
- High Availability ::- Keep applications available.
- Security ::- Protect data and cloud resources.
- Flexibility ::- Access services from anywhere.
- Cost Efficiency ::- Pay for the resources you use.
- Disaster Recovery ::- Recover data and applications after failures.

2. Cloud Deployment Models

1. Public Cloud: Cloud services are provided over the internet and shared across customers. Example: Microsoft Azure.
2. Private Cloud: Cloud infrastructure is dedicated to a single organization.
3. Hybrid Cloud: Combination of public cloud and private cloud.

3. Cloud Service Models

Model| Meaning| Example
IaaS| Infrastructure as a Service| Azure Virtual Machines
PaaS| Platform as a Service| Azure App Service
SaaS| Software as a Service| Microsoft 365

- IaaS: We manage the operating system and applications, while Azure manages the physical infrastructure.
- PaaS: Azure manages the platform, and we focus on developing applications.
- SaaS: Ready-to-use software available over the internet.

4. Azure Core Architecture

- Region: A geographical area where Azure has data centers.
- Availability Zone: Separate physical locations within an Azure region to improve availability.
- Data Center: Physical facility containing servers, storage, and networking equipment.
- Resource: Any individual Azure service, such as a VM, VNet, or Storage Account.
- Resource Group: A logical container used to organize and manage Azure resources.
- Subscription: A billing and management boundary for Azure resources.
- Management Group: Used to organize multiple subscriptions.

Azure Resource Hierarchy:

Management Group → Subscription → Resource Group → Resources

## Important Azure Services

A.) **Compute Services**

```
Service| Purpose
Azure Virtual Machines| Runs Windows and Linux operating systems
VM Scale Sets| Manages multiple VMs and automatically scales them
Azure App Service| Hosts web applications
Azure Functions| Runs code without managing servers
Azure Kubernetes Service (AKS)| Manages containerized applications
```

B.) **Networking Services**

```
Service| Purpose
Virtual Network (VNet)| Creates a private network in Azure
Subnet| Divides a VNet into smaller networks
Network Security Group (NSG)| Controls inbound and outbound traffic
Load Balancer| Distributes network traffic across servers
VPN Gateway| Connects Azure networks with external networks through VPN
ExpressRoute| Provides private connectivity to Azure
VNet Peering| Connects two virtual networks
Azure DNS| Manages domain name resolution
NAT Gateway| Provides outbound internet connectivity for private resources
```
C.) **Storage Services**

```
Service| Purpose
Blob Storage| Stores unstructured data like images and files
Managed Disks| Provides storage for Virtual Machines
Azure Files| Provides cloud-based file shares
Queue Storage| Stores messages between applications
Table Storage| Stores NoSQL structured data
```
D.) **Database Services**

```
Service| Purpose
Azure SQL Database| Managed relational database
Azure SQL Managed Instance| Managed SQL Server environment
Azure Cosmos DB| Globally distributed NoSQL database
```
E.) **Identity and Security**

```
Service| Purpose
Microsoft Entra ID| Identity and access management
Azure RBAC| Controls user permissions
Azure Key Vault| Stores keys, secrets, and certificates
Microsoft Defender for Cloud| Helps protect cloud resources
Azure Firewall| Provides centralized network security
```

F.) **Monitoring and Management**

```
Service| Purpose
Azure Monitor| Monitors cloud resources
Log Analytics| Analyzes logs and collects information
Application Insights| Monitors application performance
Azure Advisor| Provides recommendations for optimization
Azure Cost Management| Tracks and manages cloud expenses
Azure Policy| Enforces organizational rules
```
## Azure vs OCI – Technical Comparison

```
Concept            Microsoft Azure       Oracle OCI
Virtual Network                 VNet        VCN
Virtual Machine            Azure VM     Compute Instance
Network Security                NSG     NSG / Security List
Object Storage          Blob Storage     Object Storage
Block Storage           Managed Disks    Block Volume
Identity                    Entra ID        IAM
Load Balancer       Azure Load Balancer   OCI Load Balancer
Key Management                Key Vault    Vault
Monitoring                  Azure Monitor  OCI Monitoring
Private Connectivity         ExpressRoute   FastConnect
VPN                           VPN Gateway  Site-to-Site VPN
```

7. Basic Security Concepts

- Authentication: Verifies who the user is.
- Authorization: Decides what the user can access.
- RBAC: Assigns permissions based on roles.
- NSG: Controls network traffic using security rules.
- Encryption: Protects data from unauthorized access.
- Key Vault: Securely stores sensitive information.

8. Azure Pricing and Billing

Azure follows a consumption-based pricing model.

- Pay only for the services and resources you use.
- Resource pricing depends on service type, region, and usage.
- Azure Pricing Calculator helps estimate costs.
- Cost Management helps monitor and control expenses.
- Unused running resources can increase the bill.

## Azure vs OCI – My Understanding

Microsoft Azure and Oracle Cloud Infrastructure (OCI) provide similar cloud computing capabilities, but their service names and implementations are different.

For example, Azure uses VNet for virtual networking, while OCI uses VCN. Similarly, Azure Virtual Machines and OCI Compute Instances provide computing resources.

Both platforms support networking, storage, security, identity management, monitoring, and high availability.

Learning OCI makes it easier to understand Azure because many fundamental cloud concepts are common across both platforms.

## Conclusion

Microsoft Azure is a powerful cloud platform used to build, deploy, manage, and scale applications.

Understanding Compute, Networking, Storage, Security, Identity, and Monitoring services provides a strong foundation for working with Azure.

# THANKYOU!