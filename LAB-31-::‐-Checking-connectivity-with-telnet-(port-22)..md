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

















