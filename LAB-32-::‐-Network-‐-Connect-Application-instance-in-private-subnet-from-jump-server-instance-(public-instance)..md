# Welcome

To Connect a server using PUTTY, we normally need it's IP address, private key and Username..
for a private instance, we cannot connect directly because it does not have a Public IP address. So we connect to the Jump/Bastion server,
which has a public IP, and then from the Jump server we connect to the private instance using it's private IP..

For, this LAB, I have a private instance named amazon_server. IT has a private IP address that can be used for communication inside the network...

## Now, Lets connect to the private instance step by step....

## Creating a Directory and Store the SSH Private Key...

Create a directory on the Jump Server to store the SSH private key securely.

```
mkdir keys
```
<img width="556" height="216" alt="image" src="https://github.com/user-attachments/assets/5c83d04e-9188-401e-8fe3-207a69014cdc" />

Now creating a file with the .pem extension. Paste the private key content into the file and save it.
```
cd keys
```
```
vi privatekey.pem
```
<img width="472" height="47" alt="image" src="https://github.com/user-attachments/assets/a8f52823-865a-4d38-9bab-cea974c5817c" />

<img width="682" height="718" alt="image" src="https://github.com/user-attachments/assets/6a57a350-5bb2-44f3-ae1a-baf3410c6b67" />




    