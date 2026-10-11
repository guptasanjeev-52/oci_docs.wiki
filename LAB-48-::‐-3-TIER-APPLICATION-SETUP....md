## Now, From this Lab we will Learn Extreme level of Advance Networking. (Industry Level)

# Three Tier Architecture ::- 3-Tier Architecture is a design in which an application is divided into three layers: Web Tier, Application Tier, and Database Tier.
The **Web Tier handles user requests**, the **Application Tier processes the requests**, and the **Database Tier stores the data**.

In OCI, we can create a Spoke VCN with **three separate subnets**: **Web Subnet, App Subnet, and Database Subnet**.
 We use security lists to control network traffic and a Load Balancer to distribute incoming requests.
The main benefit is better security, separation of responsibilities, and easier management.

***

A **3-Tier Application Architecture** is a way to divide an application into three separate layers: Web Tier, Application Tier, and Database Tier.
Each tier has its own responsibility. In OCI, we can use a Spoke VCN with three subnets to separate these layers and manage network security.
This setup helps us understand subnet design, traffic flow, security lists, gateways, and load balancing.

## 1.) Tier 1 — Web Tier (public)

**The Web Tier is the first layer through which users access the application.**

**Purpose::- To receive and handle web requests from users.**

- It serves web pages to users.
- It can use web servers such as Apache or NGINX.
- HTTP normally uses TCP port 80, and HTTPS normally uses TCP port 443.
- A Load Balancer can distribute incoming requests to configured backend servers.
- In our basic design, the Web Subnet is public-facing.

## 2.) Tier 2 — Application Tier (Private)

**The Application Tier handles the main processing of the application.**

**Purpose::- To process requests and perform application tasks.**

- It runs the application server or application code.
- It processes user requests.
- It communicates with the Web Tier and Database Tier.
- It is placed in a private subnet in our basic design.
- It should accept traffic only from authorized sources.

## 3.) Tier 3 — Database Tier

**The Database Tier stores and manages application data.**

**Purpose::- To store, retrieve, and update data when required.**

- It stores information such as customer details, product information, and orders.
- The Application Tier communicates with the database when data is needed.
- It is placed in a private database subnet in our basic design.
- Database access should be allowed only from authorized application servers.

## Main OCI Components..

**- Spoke VCN: Provides a virtual network for the application resources.**
**- Web Subnet: Hosts the public-facing entry point and web resources, depending on the design.**
**- App Subnet: Hosts the application server in a private network.**
**- Database Subnet: Hosts the database in a private network.**
**- Security Lists: Control permitted inbound and outbound traffic at the subnet level.**
**- Load Balancer: Distributes incoming requests across configured backend servers.**
**- Internet Gateway (IGW): Provides a route for permitted internet traffic to and from public resources.**
**- NAT Gateway: Allows private resources to initiate outbound internet connections without requiring public IP addresses.**

## Basic Security Rules..

Always give App subnet CIDR..
Traffic only For Web Subnet Can go to the App Subnet and Only the Traffic From App Subnet traffic goes to the Database Subnet..

- Allow HTTP/HTTPS traffic to the public-facing entry point when required.
- Allow application traffic only from the authorized Web Tier or Load Balancer, according to the design.
- Allow database traffic only from the authorized Application Tier.
- Do not expose the database directly to the public internet.
- Configure route tables and security lists according to the required traffic flow.

## Security List...

1.) WEB SUBNET ::- ( Ingress >> 0.0.0.0/0  //  Egress >> App subnet CIDR.)

2.) APPLICATION (App) SUBNET ::- ( Ingress >> Web Subnet CIDR //  Egress >> Both Web/Database subnet CIDR.)

3.) DATABASE SUBNET ::- ( Ingress >> App Subnet CIDR //  Egress >> App subnet CIDR.)

## Gateway...

1.) WEB SUBNET ::- Internet Gateway.

2.) APPLICATION (App) SUBNET ::- NAT / Service Gateway.

3.) DATABASE SUBNET ::- DB is very secure and isolated place. So we don't give any Gateway. Only we give the single Way that reach to the Database with the help of Security List From the Application Subnet Only Traffic Goes their...

## Conclusion

A 3-Tier Application Setup separates the web, application, and database functions into different layers. In OCI, using separate subnets in a Spoke VCN helps organize resources and control traffic between them.
This is a basic introduction to 3-Tier Architecture, subnet design, security lists, gateways, and Load Balancer traffic flow.

# Now, Setting Up the 3 Tier Architecture. Creating 3 Subnets in Spoke Vcn with Dedicated Route Tables and Security Lists

<img width="1182" height="507" alt="image" src="https://github.com/user-attachments/assets/bef920dd-17f8-4552-8ce0-0d3cbe93eb78" />
<img width="1280" height="409" alt="image" src="https://github.com/user-attachments/assets/8d8988e4-be2a-4865-b3d8-add3bdec67f7" />

## Creating spoke_3tier_vcn in the spoke-network_compartment..

<img width="1224" height="541" alt="image" src="https://github.com/user-attachments/assets/b72a1ed6-4802-4021-8f6c-47ae84d50edf" />

## Creating 3 Subnets according to the 3 Tier Architecture..

<img width="1165" height="211" alt="image" src="https://github.com/user-attachments/assets/e1fb815c-1f5a-4604-8387-e30b6ce0ed4d" />
<img width="1258" height="481" alt="image" src="https://github.com/user-attachments/assets/3f8fa84b-a0f7-4488-825e-46595072352b" />

## Creating Security list for 3 Subnets..

<img width="1160" height="513" alt="image" src="https://github.com/user-attachments/assets/167d0759-d245-4113-8867-566786c72252" />
<img width="1297" height="175" alt="image" src="https://github.com/user-attachments/assets/9703a9df-907b-4932-a672-b4a981ece6ae" />
<img width="1289" height="380" alt="image" src="https://github.com/user-attachments/assets/aba149f8-20ef-4798-b3f4-5296f04403a1" />
<img width="1306" height="352" alt="image" src="https://github.com/user-attachments/assets/70a6314e-35e4-4f2a-9cfe-cbe904ac5606" />

<img width="1310" height="190" alt="image" src="https://github.com/user-attachments/assets/dffc2733-aa9e-4420-9cf7-e5d3fb680b87" />
<img width="1297" height="380" alt="image" src="https://github.com/user-attachments/assets/08f89db8-825d-423b-b7d7-ddc1c60a1854" />
<img width="1282" height="389" alt="image" src="https://github.com/user-attachments/assets/02eecf47-9f19-4585-bac5-b16f311e0cb2" />

<img width="1259" height="190" alt="image" src="https://github.com/user-attachments/assets/208325f3-68a3-49a9-8315-1a1177f0ce2b" />
<img width="1300" height="379" alt="image" src="https://github.com/user-attachments/assets/90be78d8-e2e9-4059-b955-6a76507ad771" />
<img width="1282" height="341" alt="image" src="https://github.com/user-attachments/assets/2c90a609-ae24-4cc1-9aa6-23de3679c92b" />

## Now, Creating Gateways.. Internet, NAT and Service Gateways..

## Creating Route Tables for subnets, attaching it to subnet, and adding the gateways in the route rules..

Internet Gateway is attached to web_subnet-rt
NAT and Service Gateway are attached to app_subnet-rt

<img width="1317" height="141" alt="image" src="https://github.com/user-attachments/assets/d84ef8ad-9aa6-419c-9894-508dbb93d665" />
<img width="1265" height="520" alt="image" src="https://github.com/user-attachments/assets/71bad475-13d2-4db5-8d44-0dd1490d1192" />

# THANKYOU!



















