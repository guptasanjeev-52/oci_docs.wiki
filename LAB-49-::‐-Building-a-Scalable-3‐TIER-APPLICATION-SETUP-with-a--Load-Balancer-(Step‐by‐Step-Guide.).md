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

## HUB VCN Rules...

<img width="1336" height="373" alt="image" src="https://github.com/user-attachments/assets/a3e324db-0bb4-4b5f-8438-9586d465d612" />
<img width="1305" height="345" alt="image" src="https://github.com/user-attachments/assets/5d0f3ceb-79ef-48fe-b134-0817b2eeee4d" />
<img width="1290" height="266" alt="image" src="https://github.com/user-attachments/assets/2b0fe7c0-ca80-4f9d-a376-f067da7224fd" />
<img width="1316" height="447" alt="image" src="https://github.com/user-attachments/assets/c2a4bce4-4d3d-4904-b61d-4d1e76e3f292" />
<img width="1284" height="364" alt="image" src="https://github.com/user-attachments/assets/51c7f0ed-103c-4fb4-ab41-70bab9c70e98" />

***

<img width="1182" height="507" alt="image" src="https://github.com/user-attachments/assets/bef920dd-17f8-4552-8ce0-0d3cbe93eb78" />
<img width="1280" height="409" alt="image" src="https://github.com/user-attachments/assets/8d8988e4-be2a-4865-b3d8-add3bdec67f7" />

## Creating spoke_3tier_vcn in the spoke-network_compartment..

<img width="1224" height="541" alt="image" src="https://github.com/user-attachments/assets/b72a1ed6-4802-4021-8f6c-47ae84d50edf" />

## Creating 3 Subnets according to the 3 Tier Architecture..

<img width="1318" height="140" alt="image" src="https://github.com/user-attachments/assets/af4748ee-cb9f-40eb-9952-3438f624f650" />
<img width="1296" height="492" alt="image" src="https://github.com/user-attachments/assets/b607ca7e-3e96-482b-8cce-eb6eea454229" />

## Creating Seprate-seprate Security List For 3 Subnets..

<img width="1260" height="552" alt="image" src="https://github.com/user-attachments/assets/45aecbfc-f0a7-482a-802d-d07ca0839af8" />

## Now, firstly Creating the Gateway and Route table and then attaching the gateway, route-rules, and security rules to the WEB Subnet Manually.

<img width="1334" height="508" alt="image" src="https://github.com/user-attachments/assets/138bd5fb-1795-41f0-a430-8eb40b204624" />
<img width="1304" height="535" alt="image" src="https://github.com/user-attachments/assets/24ed9375-4a1c-4be6-85e0-62a253916538" />
<img width="428" height="119" alt="image" src="https://github.com/user-attachments/assets/a47daf76-4d9d-46ed-9b1c-bdd117974074" />
<img width="1297" height="453" alt="image" src="https://github.com/user-attachments/assets/7fa07104-7ed4-41d2-a6d7-f68d719b3eb2" />
<img width="633" height="468" alt="image" src="https://github.com/user-attachments/assets/4eebd840-f5a9-4882-8b2d-5c01e1e32d7a" />
<img width="1353" height="538" alt="image" src="https://github.com/user-attachments/assets/8c5332e6-4fb8-4c5a-a995-dd7a602904cf" />
<img width="1288" height="525" alt="image" src="https://github.com/user-attachments/assets/69ee8f6b-f46e-43fc-9d67-c7a127147be2" />

**Adding Manually Created Route Table..**

<img width="1059" height="538" alt="image" src="https://github.com/user-attachments/assets/22767474-aea2-4b95-8c50-d9a5c39b8eee" />
<img width="592" height="121" alt="image" src="https://github.com/user-attachments/assets/f8d3e6a9-9203-4057-8740-e52e0dbdfbe9" />

**Adding Manually Created Security list to Rules..**

<img width="1309" height="533" alt="image" src="https://github.com/user-attachments/assets/10eeb636-2bfd-4716-b628-5cf394eb83ef" />
<img width="1326" height="522" alt="image" src="https://github.com/user-attachments/assets/1a88f973-0470-46fe-9c95-b774086bd00d" />
<img width="1296" height="244" alt="image" src="https://github.com/user-attachments/assets/bc6ddb6b-b272-44da-8023-b32e426c1c4b" />
<img width="1290" height="410" alt="image" src="https://github.com/user-attachments/assets/f300adf8-d699-401f-a46f-37b9c1f451c2" />
<img width="1302" height="347" alt="image" src="https://github.com/user-attachments/assets/154be4c4-19e1-4422-8a31-c62e74c01980" />

## Now, Secondly Creating the Gateway and Route table and then attaching the gateway, route-rules, and security rules to the WEB Subnet Manually.






<img width="1341" height="245" alt="image" src="https://github.com/user-attachments/assets/318fe43b-1db8-4036-8dab-3c155ba9ffbc" />
<img width="1315" height="493" alt="image" src="https://github.com/user-attachments/assets/cc8d94dc-ae40-44de-8ed4-bae01a972e91" />
<img width="1300" height="412" alt="image" src="https://github.com/user-attachments/assets/d2ce8d4c-2e66-4722-b9e4-1f9aafaff8f9" />
<img width="1314" height="240" alt="image" src="https://github.com/user-attachments/assets/98952f5e-b5c0-4bd1-96fa-fa84a1cef2c2" />
















