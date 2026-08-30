# welcome..

**TELNET **::- It's an combination of PVT IP + PORT NO. (Used to check the connectivity on the different servers with the help of the Private IP & Port.)

## First login into the PUBLIC SERVER then with the help of instance BASTION_SERVER1 we are logging into the PRIVATE SUBNETS.

## Everything is only for the Private Instance in the private Subnets.

Firstly we have to create an instance bastion_server1 in the public subnet.
Now, we are going to create New Instance amazon_server in the private subnet to test TCP connectivity on Port 22 of this instance from bastion_server-01 using the Telnet.

<img width="1295" height="498" alt="image" src="https://github.com/user-attachments/assets/256fd9af-ef4c-4807-b8f1-76afb062bd55" />

## PING Not Working...

<img width="605" height="309" alt="image" src="https://github.com/user-attachments/assets/45f776b5-f2c0-4995-a126-ffb2d594f5fc" />

## So, Now we are Allowing Required Protocols in Security List..

<img width="1284" height="210" alt="image" src="https://github.com/user-attachments/assets/829917bf-4c5c-461b-83b1-71345a00975f" />
<img width="1143" height="503" alt="image" src="https://github.com/user-attachments/assets/f287c055-794b-44be-941e-3418a1b80faf" />

<img width="1088" height="539" alt="image" src="https://github.com/user-attachments/assets/1b78d116-f6bf-40f8-9e88-23206aeda8e9" />

<img width="1300" height="532" alt="image" src="https://github.com/user-attachments/assets/df7686fc-5773-477a-b03b-b847f3424fca" />
<img width="1295" height="435" alt="image" src="https://github.com/user-attachments/assets/43f52b6a-3dcb-4c47-bcb1-bd069590c960" />

## Checking Basic Network Connectivity...

**Using ping to verify that the Bastion_Server1 (Jump server) can reach the Amazon_server (private instance)**.
**0% packet loss**

<img width="679" height="358" alt="image" src="https://github.com/user-attachments/assets/e428285d-2f70-45b6-ae03-6a93b21df1a6" />

## Now, Installing Telnet...

first Add rule in Security List of PUBLIC SUBNET...

<img width="1303" height="172" alt="image" src="https://github.com/user-attachments/assets/dbf4d15c-7580-4cf2-969a-a89c7b214549" />

## In EGRESS RULE..

<img width="1287" height="367" alt="image" src="https://github.com/user-attachments/assets/e64f1651-8676-447b-b06f-2aef0fd49f42" />

```
yum install telnet
```
<img width="1348" height="529" alt="image" src="https://github.com/user-attachments/assets/01893c4a-1583-4563-9f4f-4ff7819d40d6" />

Now we will run 
```
telnet 10.0.1.205 22 
```   
to test TCP connectivity on Port 22 of amazon_server, which will verify login into the amazon_server.

<img width="450" height="75" alt="image" src="https://github.com/user-attachments/assets/5ac14c49-49f7-4515-b63f-0e3f8a076a01" />
<img width="272" height="78" alt="image" src="https://github.com/user-attachments/assets/005ddd89-673b-4af5-8530-ca74b42427e6" />

### Connection Successful..

# THANKYOU !


















