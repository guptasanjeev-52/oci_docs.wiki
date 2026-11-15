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




_1A9AB7CD1D9AB792D6B6020249921654.tickettool.shadatauniversity.com

6F4AC3521A376214F593A0CA0999C943.CE37C95905BCA9F1E34FABF6A121A1F7.180c393e25bd13a.comodoca.com

3600 (or lower)










