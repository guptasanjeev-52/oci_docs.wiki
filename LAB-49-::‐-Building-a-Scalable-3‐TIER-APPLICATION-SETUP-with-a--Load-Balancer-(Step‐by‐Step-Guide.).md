# In this lab, we will learn how to create a scalable three-tier application in Oracle Cloud Infrastructure (OCI) using a Load Balancer..

A three-tier application has three layers **Web Tier** , **Application Tier** , and **Database Tier**. 
A Load Balancer distributes incoming user requests across multiple backend servers.
This setup improves application availability, traffic distribution, security, and scalability.

## What Is a Three-Tier Application?
A Three-Tier Architecture divides an application into three separate layers:

**Web Tier**: Receives user requests and serves web content.

**Application Tier**: Processes requests and performs application tasks.

**Database Tier**: Stores and manages application data.

Each tier has its own responsibility, making the application easier to manage and secure.

## What Is a Load Balancer?
A Load Balancer manage your Traffic & distributes incoming network traffic across multiple backend servers. Also gives you a PUBLIC IP (URL) in numbers with the help of this Outside Traffic Can reach to your Application..
For example, if 100 users access a website, the Load Balancer can distribute their requests across two web servers instead of sending every request to just one server.
Benefits::- Distributes traffic across multiple servers, Helps prevent one server from becoming overloaded.
            Improves application availability, Supports scaling by adding more backend servers.

## Horizontal Scaling ::- If you have no. of servers for same Application. It means adding more servers (instances) to handle more Traffic or Workload..
**Example**:- Imagine you have one Shop and Many Customers are Coming. One person Cannot Handle all the Customers at the Same time, 
              So you Open More Counters in the shop and Divide the Work Between Them..
              Similarly, In OCI instead of Increasing the power of One server, We add More Servers...

## ROUND ROBIN ::- It is a Service Sequence (Weighted Round robin) Giving a Weight or a Priority Number..
                   It Depends on CPU and RAM on the Servers..
(It's not mandatory, But when the Client Says then Only we Use [Industry level Things])
            
## Least Connection ::- Least Connection is Load Balancing Method That sends a new Request to the Backend Server having the Fewest Active Connections.. 

## IP HASH ::- No use in INDUSTRY..

## OCI Components Required..

In this lab, we will use the following OCI components::-

**VCN**: Creates a private virtual network for our application.

**Web Subnet**: Hosts the web tier resources.

**Application Subnet**: Hosts application servers in a private network.

**Database Subnet**: Hosts database resources in a private network.

**Load Balancer**: Distributes incoming traffic across web backend servers.

**Compute Instances**: Run the web and application servers.

**Security Lists**: Control permitted network traffic.

**Internet Gateway**: Allows permitted internet traffic to and from public resources.

**NAT Gateway**: Allows private resources to initiate outbound internet connections without public IP addresses.

**Route Tables**: Define where network traffic should go.

The exact components and subnet design depend on the lab architecture. A database service may be used instead of a database Compute Instance.

## Basic Architecture..

The traffic flow will look like this::

```
             INTERNET USERS
                    |
                    v
             INTERNET GATEWAY
                    |
                    v
              LOAD BALANCER
                    |
             +------+------+
             |             |
             v             v
         WEB SERVER 1  WEB SERVER 2
             |             |
             +------+------+
                    |
                    v
             APPLICATION TIER
                    |
                    v
              DATABASE TIER
```

This is a simplified logical diagram. In the actual OCI configuration, the Load Balancer's placement, subnet configuration, and backend connections depend on the chosen design...

## Security Rules

## Security List...

1.) WEB SUBNET ::- ( Ingress >> 0.0.0.0/0  //  Egress >> App subnet CIDR.)

2.) APPLICATION (App) SUBNET ::- ( Ingress >> Web Subnet CIDR //  Egress >> Both Web/Database subnet CIDR.)

3.) DATABASE SUBNET ::- ( Ingress >> App Subnet CIDR //  Egress >> App subnet CIDR.)

## Gateway...

1.) WEB SUBNET ::- Internet Gateway.

2.) APPLICATION (App) SUBNET ::- NAT / Service Gateway.

3.) DATABASE SUBNET ::- DB is very secure and isolated place. So we don't give any Gateway. Only we give the single Way that reach to the Database with the help of Security List From the Application Subnet Only Traffic Goes their...

We must configure security rules to control traffic between the tiers..

**Load Balancer**: Allow HTTP or HTTPS traffic from authorized users as required.

**Web Tier**: Allow incoming application traffic from the Load Balancer.

**Application Tier**: Allow traffic only from authorized web-tier resources.

**Database Tier**: Allow database traffic only from authorized application servers.

**Private Resources**: Use suitable routing for required outbound connections.

The database should not be directly accessible from the public internet.

## Load Balancer Traffic Distribution
In this lab, we will configure a Load Balancer with multiple web backend servers.
For example:
Web Server 1
Web Server 2
The Load Balancer will distribute incoming requests between these servers according to its configured policy.
We can also configure health checks to verify whether backend servers are responding correctly.
If a backend server becomes unhealthy, the Load Balancer can stop sending requests to it while it remains unhealthy.

## Lab Objectives
By completing this lab, we will learn how to:
Create a three-tier application architecture in OCI.
Configure web, application, and database subnets.
Create and configure a Load Balancer.
Add multiple backend web servers.
Configure backend sets and health checks.
Configure security lists and route tables.
Test traffic distribution through the Load Balancer.
Understand how adding backend servers helps scale an application.

## A scalable three-tier application separates the web, application, and database functions into different layers.
In OCI, a Load Balancer distributes incoming requests across multiple backend servers, helping the application handle increased traffic and improving availability.

## This lab provides practical experience with networking, security, load balancing, and application scalability in OCI.

## STEP-BY-STEP GUIDE...
 
## NEXUS ::- Network Experience & Unified Systems.

## HUb & Spoke Compartments..

<img width="803" height="469" alt="image" src="https://github.com/user-attachments/assets/d3d7fd40-ba7d-4345-8cae-3a1a059f41a6" />
<img width="1190" height="501" alt="image" src="https://github.com/user-attachments/assets/853d5e3b-bfab-40be-bddd-7e91073d885e" />

<img width="847" height="469" alt="image" src="https://github.com/user-attachments/assets/512795c5-eb96-4d9e-a5ac-fdcbe0d865fd" />
<img width="1203" height="482" alt="image" src="https://github.com/user-attachments/assets/e84008e4-3463-40bc-806e-0b53880f4cf6" />

## Now, Creating the Respective Subnets under the respective VCN.

```
Nexus-hub_vcn >>> Public Subnet.
```
```
Nexus-spoke_3tier_vcn >>> Web Subnet >> App_subnet >> Database_subnet.
```

<img width="1282" height="519" alt="image" src="https://github.com/user-attachments/assets/4a1ad261-ca98-4167-a86a-80edc536ad36" />
<img width="1230" height="448" alt="image" src="https://github.com/user-attachments/assets/9ec55b4d-f434-4c2f-87fb-76bd29d1e044" />

<img width="1056" height="402" alt="image" src="https://github.com/user-attachments/assets/96656f9d-8696-496b-92cd-6d23cb7b97ed" />
<img width="1114" height="361" alt="image" src="https://github.com/user-attachments/assets/9a09446e-4a04-4310-9516-fb0b28312d1a" />

## Nexus-Hub_vcn (Security list)..

<img width="1295" height="532" alt="image" src="https://github.com/user-attachments/assets/a31077b7-eb76-4bf9-8d0c-c781fdd53814" />
<img width="1308" height="190" alt="image" src="https://github.com/user-attachments/assets/ffc532da-3c1d-4327-924c-e27a415bdbba" />
<img width="1294" height="513" alt="image" src="https://github.com/user-attachments/assets/6b555dcc-663e-4fac-9e84-1f1478e62e21" />
<img width="1286" height="365" alt="image" src="https://github.com/user-attachments/assets/113706df-4bb9-4bbd-b5c1-26c89302073e" />

## Nexus-Spoke_3tier_vcn (Security list)

### 1.) WEB SUBNET..

<img width="1146" height="526" alt="image" src="https://github.com/user-attachments/assets/571fc1e1-384d-4a91-ac96-e33ee96f8a1a" />
<img width="1298" height="389" alt="image" src="https://github.com/user-attachments/assets/b101ef1c-f176-4496-a063-26a9ff990045" />
<img width="1300" height="386" alt="image" src="https://github.com/user-attachments/assets/74a8834b-de15-4853-86e4-73542032e2f0" />

### 2.) APP SUBNET..

<img width="1295" height="522" alt="image" src="https://github.com/user-attachments/assets/0108f764-0dae-4e0c-b264-bc30b1f260ae" />
<img width="1307" height="524" alt="image" src="https://github.com/user-attachments/assets/b14876fc-8cd0-4173-a32b-d86590e2342e" />
<img width="1280" height="367" alt="image" src="https://github.com/user-attachments/assets/496d43d1-a577-40c7-a33e-0603799a9347" />

### 3.) DATABASE SUBNET..

<img width="1260" height="522" alt="image" src="https://github.com/user-attachments/assets/0b2f9b62-143a-490e-9fd1-399b468d8864" />
<img width="1312" height="460" alt="image" src="https://github.com/user-attachments/assets/0155557f-dca4-4552-b506-c3ce21afbb80" />
<img width="1287" height="358" alt="image" src="https://github.com/user-attachments/assets/f1fdccba-6451-4b79-aaf0-a7d0984c770d" />

## ## Creating All Necessary Gateways..(In both Hub & Spoke)..

<img width="1288" height="538" alt="image" src="https://github.com/user-attachments/assets/4f1c29f5-d836-4c8c-acef-f257f75944ac" />
<img width="1294" height="537" alt="image" src="https://github.com/user-attachments/assets/a3bb8cdc-6c28-494d-8904-b6d208c6b1f0" />
<img width="1277" height="383" alt="image" src="https://github.com/user-attachments/assets/bc6ea079-5c0d-45d0-b236-20810f7451d5" />



















