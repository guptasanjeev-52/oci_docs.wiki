## Now, From this Lab we will Learn Extreme level of Advance Networking. (Industry Level)

# Three Tier Architecture ::- 3-Tier Architecture is a design in which an application is divided into three layers: Web Tier, Application Tier, and Database Tier.
The **Web Tier handles user requests**, the **Application Tier processes the requests**, and the **Database Tier stores the data**.

In OCI, we can create a Spoke VCN with **three separate subnets**: **Web Subnet, App Subnet, and Database Subnet**.
 We use security lists to control network traffic and a Load Balancer to distribute incoming requests.
The main benefit is better security, separation of responsibilities, and easier management.

***

A  ** 3-Tier Application Architecture**  is a way to divide an application into three separate layers: Web Tier, Application Tier, and Database Tier.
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


