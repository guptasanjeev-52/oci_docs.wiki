# HTTP to HTTPS :: Secure Your Website with SSL Certificates and Load Balancers.

## In this lab, we will learn how to Convert a website From HTTP to HTTPS using an SSL Certificate and Load Balancer to make Website Communication secure..

## HTTP (Hypertext Transfer Protocol) ::-

1.) Used for Communication between Browser and Web Browser.

2.) Data is Transferred Without Encryption.

3.) Default Port ::- 80.

4.) SSL Certificate is not required.

5.) Less Secure.

## HTTPS (Hypertext Transfer Protocol Secure) ::-

1.) Secure Version of HTTP.

2.) Encrypt Data Between Browser and Web Server .

3.) Default Port ::- 443.

4.) SSL Certificate is Required.

5.) More Secure.

## SSL/TLS Certificate...

**SSL** ::- Secure Sockets Layer.
**TLS** ::- Transport Layer Security.

An SSL/TLS Certificate is a Digital Certificate that helps Establish a Secure Connection Between  a Browser and a Web Server.

1.) Encryption ::- Protect Data While It Travels Between the Browser and Server.                                                                                           
2.) Authentication ::- Helps Verify that the website is Associated with the Domain name shown in the Certificate.                                                
3.) Data Integrity ::- Helps Ensure that Data is Not Modified During Transmission Without Detection.

Note ::- SSL is a Older technology. Modern HTTPS Connection Use TLS, although people Commonly Call these SSL Certificates.

***

## Step 1.
Installing Java...
(The tool we're using to generate the details for obtaining a certificate is Key Tool, a Java-based utility)

**Login to your application server and install Java by using command**

```
ssh -i /root/ssh-keys/private_key.pem opc@10.0.1.79
```
```
dnf install java
```
```
java -version
```
<img width="829" height="717" alt="image" src="https://github.com/user-attachments/assets/c03f33fc-4236-421a-b668-217243876955" />
<img width="794" height="343" alt="image" src="https://github.com/user-attachments/assets/d93e27c0-c601-4fa6-aca3-dad8f4ae0212" />

## Creating a private key with the command below..
```
mkdir keytool
```
```
cd keytool
```
<img width="460" height="109" alt="image" src="https://github.com/user-attachments/assets/98960967-c799-497e-8a62-d81b72669f46" />

## Run the below command in the keytool directory..

```
keytool -genkey -alias test -keyalg RSA -keysize 2048 -keystore keystore.jks
```
<img width="683" height="338" alt="image" src="https://github.com/user-attachments/assets/e4063194-f184-4428-a966-53099fba8f20" />

Checking the generated key with the command below
```
keytool -list -keystore keystore.jks
```
Executing the command with in the Brief option...
```
keytool -list -keystore keystore.jks -v
```
Certificate fingerprint (SHA-256): 58:56:8F:6F:A8:33:5D:26:99:D0:79:DD:F4:4D:6E:2D:BE:5C:38:0D:48:7D:07:9A:2E:28:D5:09:09:FB:38:59

<img width="682" height="637" alt="image" src="https://github.com/user-attachments/assets/a7e1365e-5723-4bf2-9c66-78c823aec740" />

## Now, We Will Generate a CSR File

With the private key now generated, we'll use it to create a CSR (Certificate Signing Request) file. This file must be provided to the certificate authority to obtain the certificate.

We created a keystore file and a certificate request file....

```
keytool -certreq -keyalg RSA -alias test -file certreq.csr -keystore keystore.jks
```
<img width="650" height="378" alt="image" src="https://github.com/user-attachments/assets/780e8285-dc34-4cb0-a5ac-96494b2e5afa" />

<img width="1362" height="556" alt="image" src="https://github.com/user-attachments/assets/b437b352-2dea-4d4b-adcb-d9c5d40bdbf5" />
<img width="1094" height="492" alt="image" src="https://github.com/user-attachments/assets/1e09cc2d-5f28-4883-acab-d76bb98f1a0a" />
<img width="1209" height="457" alt="image" src="https://github.com/user-attachments/assets/1d1d53de-bb19-4480-aa05-e791735cd11e" />
<img width="957" height="229" alt="image" src="https://github.com/user-attachments/assets/f0f21428-b7d5-4cbe-952b-1de6c9e88157" />

## Paste Full Certificate..

<img width="1013" height="539" alt="image" src="https://github.com/user-attachments/assets/c36eb17d-8ddc-4001-a151-f7438ebd0bd4" />
<img width="1102" height="571" alt="image" src="https://github.com/user-attachments/assets/ea936b62-5b48-4b60-b475-a9961e0fc9c2" />
<img width="873" height="195" alt="image" src="https://github.com/user-attachments/assets/a7853f75-4882-4595-88e9-619fd35318b8" />
<img width="1018" height="439" alt="image" src="https://github.com/user-attachments/assets/f3d1e655-7a35-40c7-a85f-4a4b6c8daf3d" />
<img width="933" height="632" alt="image" src="https://github.com/user-attachments/assets/3485f028-901b-4f9d-a46c-7eb727a55cc9" />

## Login GODADDY...

## DNS Validation...

<img width="1248" height="343" alt="image" src="https://github.com/user-attachments/assets/28db389c-711d-48d6-9a65-0d00514008ad" />

<img width="716" height="145" alt="image" src="https://github.com/user-attachments/assets/fd1778f6-8b65-4ee2-92aa-a76130fc7560" />
<img width="1233" height="339" alt="image" src="https://github.com/user-attachments/assets/64e440b2-753a-4aef-bbc5-59dcdb51a22f" />
<img width="1280" height="464" alt="image" src="https://github.com/user-attachments/assets/49abb2e3-577a-49b3-956a-cea780b0549a" />
<img width="957" height="479" alt="image" src="https://github.com/user-attachments/assets/3f5e4ca6-ef0a-410b-8f43-9c90a46ea793" />
<img width="1030" height="534" alt="image" src="https://github.com/user-attachments/assets/bdbe82ea-79aa-44ea-b1bd-1a58766f126c" />
<img width="987" height="493" alt="image" src="https://github.com/user-attachments/assets/c4ac7f1e-fb5e-4051-8dfb-11ba5ab69df7" />

## Extract the Downloaded .Zip archieve to access the Certificate Files..

```
keytool -importkeystore -srckeystore keystore.jks -destkeystore keystore.p12 -srcstoretype jks -deststoretype pkcs12
```
<img width="751" height="140" alt="image" src="https://github.com/user-attachments/assets/78619a8e-aa2c-4d7c-b31d-7ea64dfc1339" />
```
openssl pkcs12 -nodes -in keystore.p12 -out keystore.pem
```
<img width="696" height="175" alt="image" src="https://github.com/user-attachments/assets/55307b9e-8112-4159-ab40-ca2cd91721bb" />

```
cat keystore.pem
```
<img width="667" height="435" alt="image" src="https://github.com/user-attachments/assets/807fddfe-ead4-4545-809e-e0353a5ae8dc" />
<img width="710" height="346" alt="image" src="https://github.com/user-attachments/assets/10b0709a-94d5-4bb4-afa7-5d21c85a5715" />

## Then, firstly Update the Web-Subnet Security list... Add Ingress Rule To Allow the HTTPS Traffic (TCP Port 443)

<img width="1114" height="244" alt="image" src="https://github.com/user-attachments/assets/4f181c84-b7d2-4c0d-a8e7-a20c694497bd" />
<img width="1094" height="462" alt="image" src="https://github.com/user-attachments/assets/16b61320-82f6-4ec5-81a8-96771846979b" />
<img width="1072" height="374" alt="image" src="https://github.com/user-attachments/assets/8a4b89ff-0c35-46f7-a89e-ae1663903f83" />

## Then, We will Go to the Load balancer... Importing the Certificate and Configure an HTTPS Listener in OCI.

## Certificate....

<img width="1090" height="454" alt="image" src="https://github.com/user-attachments/assets/dd55a42a-4973-4f61-bf91-c3f0eabdba51" />
<img width="1119" height="365" alt="image" src="https://github.com/user-attachments/assets/1be21516-a601-4938-97cf-3ce4a705c1ff" />
<img width="1077" height="288" alt="image" src="https://github.com/user-attachments/assets/04cab99a-e6f0-4fdd-ac1e-a641fc08b916" />
<img width="999" height="364" alt="image" src="https://github.com/user-attachments/assets/af2df707-3f72-44df-b598-4ec644f33b9f" />
<img width="940" height="122" alt="image" src="https://github.com/user-attachments/assets/c89a1561-08ee-48f9-9700-043c30b40d78" />
<img width="954" height="343" alt="image" src="https://github.com/user-attachments/assets/d8cfe923-99ed-4256-a599-3d64270ccc31" />
<img width="850" height="126" alt="image" src="https://github.com/user-attachments/assets/53ffc61e-8a7f-4890-8bc5-c0e7002b235b" />
<img width="681" height="187" alt="image" src="https://github.com/user-attachments/assets/612a7c7e-c2f2-4231-b589-1b7dd616812a" />
<img width="845" height="128" alt="image" src="https://github.com/user-attachments/assets/8208a162-f2b5-475d-ad68-3e01a2eafa9e" />
<img width="245" height="79" alt="image" src="https://github.com/user-attachments/assets/4e8d8dd9-98c0-4734-98a1-a19ff4579f6a" />
<img width="1095" height="540" alt="image" src="https://github.com/user-attachments/assets/412e17b8-f26b-4a46-9238-5c79caaaae6e" />

## Listener...

<img width="1102" height="525" alt="image" src="https://github.com/user-attachments/assets/6201dde9-7a3c-4ebd-8ba9-1fdd8ef9ec5c" />
<img width="894" height="406" alt="image" src="https://github.com/user-attachments/assets/be0c061d-9fc3-44d0-a4f1-cb31197e1fba" />
<img width="840" height="243" alt="image" src="https://github.com/user-attachments/assets/16d91f83-759b-4973-b8e3-1f1786ced739" />
<img width="434" height="193" alt="image" src="https://github.com/user-attachments/assets/18473b12-8efc-407e-bf7c-a7967095bc26" />
<img width="900" height="357" alt="image" src="https://github.com/user-attachments/assets/37fd90be-927e-4378-a77c-c1ea132d31cf" />
<img width="1213" height="261" alt="image" src="https://github.com/user-attachments/assets/88d01ae8-4946-4769-a76c-03a9b86942fe" />
<img width="445" height="152" alt="image" src="https://github.com/user-attachments/assets/75ec4c8b-611c-414c-9be5-d15783926e90" />
<img width="244" height="96" alt="image" src="https://github.com/user-attachments/assets/e7fd2317-7d6f-4e5a-9fa7-c728bab70a97" />
<img width="1093" height="549" alt="image" src="https://github.com/user-attachments/assets/93a94dd2-85ff-4cd5-bed4-e38b9bfdf1b0" />

## Verifying the Load Balancer..

<img width="1094" height="536" alt="image" src="https://github.com/user-attachments/assets/dffd9ed7-f321-438a-9136-ecff1747ed5d" />
<img width="537" height="502" alt="image" src="https://github.com/user-attachments/assets/0a377b02-bea5-44bd-942b-64750cbfb0f3" />
<img width="1094" height="501" alt="image" src="https://github.com/user-attachments/assets/22563c07-bfab-41dc-b1ab-fe652b811ee7" />

## Removed HTTP listener and Now, Also Deleting the port 80 HTTP traffic from the WEB SUBNET Security List..

<img width="1093" height="539" alt="image" src="https://github.com/user-attachments/assets/942b3163-9680-43bb-9b24-9732da36c1b9" />

# TESTING..

<img width="947" height="599" alt="image" src="https://github.com/user-attachments/assets/915e4c11-3df6-44c6-a046-b39703efbffe" />
<img width="829" height="586" alt="image" src="https://github.com/user-attachments/assets/cb3c641c-5ca8-41ff-b973-2d1b691bd76c" />











