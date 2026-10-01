# NAT Gateway - Connect Private Instance to Internet...

## IN this Lab, we will Create a NAT Gateway and Configure that Routing So that a Private Instance Can Access the Internet Securely Without Being Directly Exposed to Inbound Internet Traffic....
  
  NAT Gateway is used to Provide one-way internet Connectivity to resources in a Private Subnet. It allows a Private Instance to access the Internet
For Outbound Connections, Such as Downloading Updates, Installing Packages, Or Accessing External Services...

  The Private Instance Does not Need a PUBLIC IP and Internet Users Cannot directly initiate a Connection to the Private Instance Through the 
 NAT Gateway...

***

## Now, Firstly We will Create the NAT Gateway...and We will Setup into the Route Table...  

```
Burger menu > Networking > Virtual cloud networks > spoke_vcn (VCN) > Gateways > NAT Gateways
```

<img width="1300" height="204" alt="image" src="https://github.com/user-attachments/assets/5ed7ec72-6831-4fb2-baf5-2f1562f33b49" />
<img width="498" height="229" alt="image" src="https://github.com/user-attachments/assets/8af9848d-2ac9-4268-aa6f-1a0e7bad04cb" />
<img width="1310" height="435" alt="image" src="https://github.com/user-attachments/assets/139fe46a-ed33-4f6a-b85a-a80bc5209ada" />

<img width="1274" height="361" alt="image" src="https://github.com/user-attachments/assets/680499a3-8545-40a6-a8ce-40859999219e" />

## Now Adding Gateway into Route Table..

<img width="1311" height="249" alt="image" src="https://github.com/user-attachments/assets/71716d42-b331-4f70-8498-32ca54a175a0" />
<img width="1309" height="407" alt="image" src="https://github.com/user-attachments/assets/2993a37a-00d6-431a-a1ee-bffcc0fb6c49" />
<img width="765" height="201" alt="image" src="https://github.com/user-attachments/assets/c9a51ef4-4511-45f2-aad3-244b60aa0c30" />
<img width="1080" height="421" alt="image" src="https://github.com/user-attachments/assets/90469fbc-46a4-4c90-8843-520f3cdae8ae" />
<img width="1203" height="418" alt="image" src="https://github.com/user-attachments/assets/7f3bad7b-cb08-4ae6-88e1-5207ae78c6f2" />

**Added Successfully...**

<img width="1290" height="449" alt="image" src="https://github.com/user-attachments/assets/769aa40b-3508-4d16-bc9b-ec5005c50574" />

## TESTING...

  **Before, Testing We Will check the Security list...Mainly the Egress Rule It Should be Allowed ALL PROTOCOLS (0.0.0.0/0)...**

<img width="687" height="241" alt="image" src="https://github.com/user-attachments/assets/6aff34d6-8cb1-47bb-99a5-822612ad39a5" />
<img width="1282" height="460" alt="image" src="https://github.com/user-attachments/assets/7df54cf2-19ab-4bad-b20f-b53b890d0968" />
<img width="1293" height="363" alt="image" src="https://github.com/user-attachments/assets/47ddb69a-ae59-4d7d-b507-64fcc6cde57c" />

<img width="697" height="534" alt="image" src="https://github.com/user-attachments/assets/542d3b3f-d16f-45c1-85b3-65348e0e72fa" />

```
sudo dnf check-update
```

<img width="789" height="719" alt="image" src="https://github.com/user-attachments/assets/480d995e-5021-4e69-ba9d-259b31300386" />
<img width="753" height="715" alt="image" src="https://github.com/user-attachments/assets/53f4840b-b478-4851-ad3b-30e83590e833" />

## SUCCESSFUL..

# THANKYOU!





















