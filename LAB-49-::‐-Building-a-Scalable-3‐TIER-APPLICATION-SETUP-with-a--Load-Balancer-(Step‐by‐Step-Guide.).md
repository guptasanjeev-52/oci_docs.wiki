# Welcome...

1. Introduction
In this lab, we will learn how to create a scalable three-tier application in Oracle Cloud Infrastructure (OCI) using a Load Balancer.
A three-tier application has three layers: Web Tier, Application Tier, and Database Tier. A Load Balancer distributes incoming user requests across multiple backend servers.
This setup improves application availability, traffic distribution, security, and scalability.
2. What Is a Three-Tier Application?
A Three-Tier Architecture divides an application into three separate layers:
Web Tier: Receives user requests and serves web content.
Application Tier: Processes requests and performs application tasks.
Database Tier: Stores and manages application data.
Each tier has its own responsibility, making the application easier to manage and secure.
3. What Is a Load Balancer?
A Load Balancer distributes incoming network traffic across multiple backend servers.
For example, if 100 users access a website, the Load Balancer can distribute their requests across two web servers instead of sending every request to just one server.
Benefits:
Distributes traffic across multiple servers.
Helps prevent one server from becoming overloaded.
Improves application availability.
Supports scaling by adding more backend servers.
4. What Is Scalability?
Scalability means increasing or decreasing application resources according to workload.
For example, if website traffic increases, we can add another web server and register it with the Load Balancer.
This helps the application handle more users.
5. OCI Components Required
In this lab, we will use the following OCI components:
VCN: Creates a private virtual network for our application.
Web Subnet: Hosts the web tier resources.
Application Subnet: Hosts application servers in a private network.
Database Subnet: Hosts database resources in a private network.
Load Balancer: Distributes incoming traffic across web backend servers.
Compute Instances: Run the web and application servers.
Security Lists: Control permitted network traffic.
Internet Gateway: Allows permitted internet traffic to and from public resources.
NAT Gateway: Allows private resources to initiate outbound internet connections without public IP addresses.
Route Tables: Define where network traffic should go.
Note: The exact components and subnet design depend on the lab architecture. A database service may be used instead of a database Compute Instance.
6. Basic Architecture
The traffic flow will look like this:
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
This is a simplified logical diagram. In the actual OCI configuration, the Load Balancer's placement, subnet configuration, and backend connections depend on the chosen design.
7. Security Rules
We must configure security rules to control traffic between the tiers.
Load Balancer: Allow HTTP or HTTPS traffic from authorized users as required.
Web Tier: Allow incoming application traffic from the Load Balancer.
Application Tier: Allow traffic only from authorized web-tier resources.
Database Tier: Allow database traffic only from authorized application servers.
Private Resources: Use suitable routing for required outbound connections.
The database should not be directly accessible from the public internet.
8. Load Balancer Traffic Distribution
In this lab, we will configure a Load Balancer with multiple web backend servers.
For example:
Web Server 1
Web Server 2
The Load Balancer will distribute incoming requests between these servers according to its configured policy.
We can also configure health checks to verify whether backend servers are responding correctly.
If a backend server becomes unhealthy, the Load Balancer can stop sending requests to it while it remains unhealthy.
9. Lab Objectives
By completing this lab, we will learn how to:
Create a three-tier application architecture in OCI.
Configure web, application, and database subnets.
Create and configure a Load Balancer.
Add multiple backend web servers.
Configure backend sets and health checks.
Configure security lists and route tables.
Test traffic distribution through the Load Balancer.
Understand how adding backend servers helps scale an application.
10. Conclusion
A scalable three-tier application separates the web, application, and database functions into different layers.
In OCI, a Load Balancer distributes incoming requests across multiple backend servers, helping the application handle increased traffic and improving availability.
This lab provides practical experience with networking, security, load balancing, and application scalability in OCI.