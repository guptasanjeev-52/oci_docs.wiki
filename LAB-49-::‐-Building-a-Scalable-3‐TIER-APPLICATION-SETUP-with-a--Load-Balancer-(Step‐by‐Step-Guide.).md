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

<img width="1296" height="537" alt="image" src="https://github.com/user-attachments/assets/1fed1a3b-d507-47b8-b823-0683c074286b" />
<img width="1312" height="552" alt="image" src="https://github.com/user-attachments/assets/0ad8fd45-598f-436a-b247-b26e160a5a3b" />
<img width="1293" height="386" alt="image" src="https://github.com/user-attachments/assets/25af668c-1921-42d1-952d-e72d4e392fba" />
<img width="1285" height="388" alt="image" src="https://github.com/user-attachments/assets/361e152f-cd5d-491c-9c48-0867df870ec7" />
<img width="1309" height="409" alt="image" src="https://github.com/user-attachments/assets/b26b3afd-f1dd-4669-b8c8-a6cd5ee070b5" />

## Adding Routing Rules in Route Table...(In both Hub & Spoke)..

### HUB.

<img width="915" height="141" alt="image" src="https://github.com/user-attachments/assets/dff3320a-f6c8-47f8-a717-d7aefd678f03" />
<img width="667" height="90" alt="image" src="https://github.com/user-attachments/assets/f24b11df-5d16-496d-8f00-2a95f3dee281" />
<img width="1272" height="477" alt="image" src="https://github.com/user-attachments/assets/3d5197b7-1fac-404d-ba16-47d643131eed" />

### SPOKE.

<img width="457" height="82" alt="image" src="https://github.com/user-attachments/assets/73c4445b-222e-4a6a-8406-67e8f7a7f76a" />
<img width="781" height="138" alt="image" src="https://github.com/user-attachments/assets/b5a783e0-0c35-43e9-b96c-c6c34c90d0c1" />
<img width="1299" height="540" alt="image" src="https://github.com/user-attachments/assets/3e18c88e-ab14-4f1e-b25d-f4ae84b6c2fb" />

<img width="822" height="145" alt="image" src="https://github.com/user-attachments/assets/18c3d138-3efa-4b0f-bea8-9be93c9d7c80" />
<img width="479" height="82" alt="image" src="https://github.com/user-attachments/assets/79f0e6c5-858b-4e87-8b37-99026da35f6b" />
<img width="1279" height="518" alt="image" src="https://github.com/user-attachments/assets/b9069c9b-1833-4b1e-a717-299172909db2" />

<img width="720" height="144" alt="image" src="https://github.com/user-attachments/assets/06c52719-6a30-41b3-8af4-198a0f6f8d77" />
<img width="627" height="75" alt="image" src="https://github.com/user-attachments/assets/dde28a8b-7cb2-4067-882a-fe83a782044e" />
<img width="1279" height="543" alt="image" src="https://github.com/user-attachments/assets/5acfb0d4-2b4f-4d53-b9c8-e39b55b292d7" />

## Deploy Jump/Host(Bastion) server and Amazon (App) server...

 After Completing the Network Setup in OCI,I am now Moving to the server deployment phase. Now, I will Create a Jump/Host Called Bastion_server inside    the Public_subnet to access the private Environment. I will also launch an Application server named Amazon_server in the App_subnet.
 Finally, I will Configure the Amazon_server to display an index.html webpage representing the Amazon Application.

## Bastion_server.

<img width="534" height="132" alt="image" src="https://github.com/user-attachments/assets/b29472d9-81c0-4503-8725-9580bd36254a" />
<img width="701" height="535" alt="image" src="https://github.com/user-attachments/assets/602185d9-5d78-4e0f-ad26-f922a9ff7a89" />
<img width="553" height="529" alt="image" src="https://github.com/user-attachments/assets/0fc70135-bf6b-44de-993a-7f8516aa855f" />
<img width="661" height="289" alt="image" src="https://github.com/user-attachments/assets/38174b94-bad3-4cc3-8d9d-94181beda717" />
<img width="668" height="392" alt="image" src="https://github.com/user-attachments/assets/d7cdf6bd-7027-4efe-a9c7-086991ffcd13" />

```
ssh -i /path-to-private-key opc@public-IP
```
```
ssh -i /root/ssh-keys/private_key.pem opc@129.213.154.55
```
```
sudo dnf install telnet
```

<img width="818" height="690" alt="image" src="https://github.com/user-attachments/assets/11e0df91-688c-4eba-bbb9-98c1313505aa" />
<img width="309" height="93" alt="image" src="https://github.com/user-attachments/assets/b55fddc0-5a6d-4407-8913-18c06b2ab248" />

```
mkdir ssh-keys
```
## Paste the private key which had been received while creating the Bastion server Instance.. 
```
vi /root/ssh-keys/private_key.pem
```
```
chmod 400 /root/ssh-keys/private_key.pem
```
```
ls -lrth ssh-keys
```
<img width="581" height="183" alt="image" src="https://github.com/user-attachments/assets/d63bde93-4186-4943-8584-407781d32dfe" />

## Amazon_server.

<img width="644" height="547" alt="image" src="https://github.com/user-attachments/assets/732437ae-68e1-4b21-babf-db6c7e77b066" />
<img width="630" height="507" alt="image" src="https://github.com/user-attachments/assets/79e06f21-dca7-480f-ac02-e12e0c6d8d74" />
<img width="644" height="377" alt="image" src="https://github.com/user-attachments/assets/1eb5da20-4c5e-495b-bc20-b77515ee9c58" />
<img width="622" height="129" alt="image" src="https://github.com/user-attachments/assets/88ecbaf3-aa5e-406d-ad83-167d49b817a1" />

```
ssh -i /root/ssh-keys/private_key.pem opc@10.0.1.79
```
<img width="682" height="220" alt="image" src="https://github.com/user-attachments/assets/3100c107-ebac-4609-99eb-ecaa40f0b11f" />

```
sudo dnf install httpd
```
<img width="1095" height="534" alt="image" src="https://github.com/user-attachments/assets/5d3d9b0c-f757-4a9b-b982-ec0acfc69c63" />
<img width="1344" height="721" alt="image" src="https://github.com/user-attachments/assets/7db1f7df-c964-4f89-a63a-05c922887616" />

**If you are unable to connect to internet to download package but your connection seems complete then navigate to your ITSM_subnet-RT and delete route to Service Gateway and try again, run following command.**

```
sudo firewall-cmd --list-all
```
```
sudo firewall-cmd --permanent --add-service=http
```
```
sudo firewall-cmd --reload
```
```
sudo firewall-cmd --list-all
```
<img width="625" height="349" alt="image" src="https://github.com/user-attachments/assets/e74825d8-ffa6-4742-bc02-3c3580933fe9" />

```
ping 10.0.1.79
```
```
telnet 10.0.1.79 80
```
<img width="602" height="218" alt="image" src="https://github.com/user-attachments/assets/0f634682-ba47-42d3-a1ed-b5e6eae7c2b5" />

## While Troubleshooting in Firewall is Disabled Run this Command...
```
sudo systemctl enable httpd
```
```
sudo -i
```
```
cd /var/www/html
```
```
vi index.html
```

<img width="662" height="145" alt="image" src="https://github.com/user-attachments/assets/1f50dfb8-5f65-483c-be1b-4d10df67b3ae" />

(Github link for Html file)::- https://github.com/Ayushi-srivastav/OCI/wiki/Html-file-Script-for-ITSM-Tool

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

```
Burger menu > Networking > Load balancer (under Load Balancers)
```
<img width="675" height="499" alt="image" src="https://github.com/user-attachments/assets/945c0988-c551-4ac6-baa1-f64102ceb98d" />

## Creating a Load Balancer..

**We will Create Load Balancer Under the Spoke Network Compartment.. **

Give a Load Balancer name, select the Visibility type based on your access requirements, and choose the appropriate public IP configuration. Use **Public** visibility when the load balancer must accept traffic from external users over the internet, or** Private **visibility when access is limited to internal users, such as employees within the organization's network. If you select Public visibility, choose** Ephemeral** as the Public IP Address Type to have OCI automatically assign a temporary public IP address.

<img width="810" height="354" alt="image" src="https://github.com/user-attachments/assets/3aae680b-03de-4ab8-9f4a-1a418551fdd3" />
<img width="1329" height="353" alt="image" src="https://github.com/user-attachments/assets/bffbdd6a-c625-4836-82ba-61e7c8e27584" />
<img width="1322" height="274" alt="image" src="https://github.com/user-attachments/assets/bf2823d4-2781-494d-a2e6-1d393acda84e" />

**Select **spoke_3tier_vcn** as the VCN and **web_subnet** as the subnet. Because the load balancer is deployed in the web_subnet (a public subnet), OCI assigns it a public IP address from the subnet's associated public IP space, enabling it to receive traffic from external users.**

<img width="1334" height="276" alt="image" src="https://github.com/user-attachments/assets/81eade50-4fbe-49db-8790-e4a384777220" />

**Specify the Load Balancing Policy, then select the Compartment that contains the backend servers. Click Add Instances and choose the compute instances that will serve as the Backend Servers for the load balancer.**

<img width="1331" height="467" alt="image" src="https://github.com/user-attachments/assets/9c9b2ce3-2360-4b48-b462-8c6de8693666" />
<img width="1350" height="548" alt="image" src="https://github.com/user-attachments/assets/774991be-2c7e-42c7-aaee-77e4c0e4ceac" />
<img width="1308" height="286" alt="image" src="https://github.com/user-attachments/assets/78a214f3-7779-4181-89c8-3092402e9fba" />

**Specify the Health Check Policy by selecting the appropriate Protocol and Port. The load balancer uses these settings to periodically probe backend servers and verify that they are healthy, responsive, and capable of serving client requests.**

<img width="1283" height="291" alt="image" src="https://github.com/user-attachments/assets/db509915-2bef-48e8-9949-0e73025e6096" />
<img width="1307" height="449" alt="image" src="https://github.com/user-attachments/assets/c74c97b8-9786-4e00-8d82-8a6c8fc9360a" />

**Provide a Backend Set Name, and in the Security List section, select Manually. This allows you to configure the required security rules yourself rather than having OCI automatically create or update them, giving you greater control over network access and traffic flow to the backend servers.**

<img width="1024" height="169" alt="image" src="https://github.com/user-attachments/assets/1e4900f4-6fb0-41f2-b5c3-c3dfe8b26093" />
<img width="849" height="369" alt="image" src="https://github.com/user-attachments/assets/89014cec-a51a-4563-91f9-90d76be0501b" />

**Provide a Listener Name, select the appropriate Protocol and Port, and then create the listener. The listener acts as the entry point for client traffic, accepting incoming connections on the specified protocol and port and forwarding them to the associated backend set based on the configured load balancing policy.**

<img width="1309" height="389" alt="image" src="https://github.com/user-attachments/assets/a87fe9cf-b5cb-4d63-b0d2-0210845b74be" />
<img width="1199" height="455" alt="image" src="https://github.com/user-attachments/assets/60a80d24-4770-47b9-810e-40fc62010548" />
<img width="1346" height="538" alt="image" src="https://github.com/user-attachments/assets/fc919193-fb23-4c53-93fd-1755a7823637" />
<img width="668" height="489" alt="image" src="https://github.com/user-attachments/assets/2126db43-7e8f-4e74-8237-32ba0b195b1e" />

## Testing Application..

Now loading the app using the public Ip of Load balancer
Since we are using http protocol and https protocol we need to input,
```
 http://143.47.114.236
```
<img width="1348" height="677" alt="image" src="https://github.com/user-attachments/assets/954bd083-11cf-4471-b634-c1faed767ada" />

## Running Successfully...

# THANKYOU!






















