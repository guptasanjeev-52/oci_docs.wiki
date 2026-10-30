## Security List ::-

A Security List in Oracle Cloud Infrastructure (OCI) is used to control incoming and outgoing network traffic for resources inside a subnet.
 (**Security List works like a security guard. It checks which traffic is allowed to enter or leave our cloud network.**)
**Example**: If we want to connect to a Linux server using SSH, we can allow TCP port 22 in the Security List.

There are two types of rules::-

**Ingress Rules**: Control incoming traffic.

**Egress Rules**: Control outgoing traffic.

## What is Stateful::-
**Stateful** means OCI automatically remembers an established network connection.
When incoming traffic is allowed through a stateful rule, the response traffic is automatically allowed to return. We do not need to create a separate rule just for the response traffic.
**Example**: If we allow SSH traffic from our computer to a cloud server using a stateful rule, the server's response can return automatically.
Key Point: Stateful rules automatically allow return traffic for an established connection.

## What is Stateless::-
**Stateless** means OCI does not automatically allow return traffic based on the connection.
We must create separate rules for both incoming traffic and the corresponding outgoing response traffic.
**Example:** If we allow SSH traffic from our computer to a cloud server using a stateless rule, we must also configure the appropriate outgoing rule for the server's response traffic.
Key Point: Stateless rules require us to configure both directions of traffic explicitly.

## What is an Ingress Rule ::-
An Ingress Rule controls incoming traffic to a cloud resource.
Example: We want to connect to our Linux server using PuTTY.
We configure an Ingress Rule:
Protocol: TCP
Destination Port: 22
Source: Our public IP address
This allows SSH traffic from the specified source IP address.

## What is an Egress Rule::-
An Egress Rule controls outgoing traffic from a cloud resource.
Example: Our cloud server needs to access an external website.
We configure an appropriate Egress Rule to allow the required outgoing traffic.
Remember:
Ingress = Incoming traffic
Egress = Outgoing traffic

## How Does a Stateful Rule Work ::-
Suppose we connect to our cloud server using SSH.
We send an SSH request from our computer.
The Security List checks whether the incoming traffic is allowed.
The server receives the request.
The server sends a response.
Because the rule is stateful, OCI automatically allows the corresponding return traffic.
Result: We can communicate with the server without creating a separate rule just for the return traffic.

## How Does a Stateless Rule Work ::-
Suppose we connect to our cloud server using SSH with stateless rules.
We send an SSH request from our computer.
The Security List checks the incoming rule.
The request reaches the server if it is allowed.
The server sends a response.
We must have an appropriate outgoing rule to allow the response traffic.
Result: Both directions must be configured correctly for communication to work.

## Real-Life Example
Imagine a cloud server is like a house.
Stateful: A visitor is allowed to enter the house, and the visitor can leave through the normal return process without needing a separate permission for every response.
Stateless: The entry and return traffic must each be explicitly permitted by the applicable rules.
This example helps us understand the basic difference between stateful and stateless rules.

## Conclusion
Stateful and Stateless rules are used in OCI Security Lists to control network traffic.
Stateful rules automatically allow return traffic for established connections, making them easier to manage.
Stateless rules require separate rules for incoming and outgoing traffic, giving administrators more explicit control over traffic in both directions.

# THANKYOU!