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

## Run the below command in the keytool directory
```
keytool -genkey -alias test -keyalg RSA -keysize 2048 -keystore keystore.jks
```



 

















