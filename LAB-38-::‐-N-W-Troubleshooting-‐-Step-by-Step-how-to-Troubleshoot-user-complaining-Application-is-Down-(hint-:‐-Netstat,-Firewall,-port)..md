# Troubleshooting Application...

  Sometimes a User Reports that the **Application is Not working** or The **Application is Down**....
  This Does Not always Means that the application itself is stopped. The problem can be anywhere between the Client and the application server..
  For EX ::- The server may be reachable through PING, but a particular application port such as ( 80, 443, 8080 or 22 ) may still not be Accessible...

```
Our Basic Flow...

Client/Bastion server >>> Basic Network Connectivity >>> Ping Test >>> OCI security Rules >>> Server Firewall >>> Application Port >>> Application/Services...
```

## The Main Purpose of this Lab is to Check Each layer one by one Instead of Directly assuming that the application is Down..

<img width="1072" height="445" alt="image" src="https://github.com/user-attachments/assets/0f94147a-cd86-4783-9806-0c5cfed810aa" />

## Step by step Troubleshooting...

## Firstly, checking Normal basic Connectivity...

```
ping <application_server_ip>
```
```
192.168.0.178
```
<img width="525" height="317" alt="image" src="https://github.com/user-attachments/assets/0cc45abd-c591-4f87-93b1-13e12582e44f" />

## Secondly, checking Port Connectivity...

```
sudo dnf install telnet -y
```
<img width="681" height="616" alt="image" src="https://github.com/user-attachments/assets/113affaf-1886-4ddb-8eb8-82e897ef2fc0" />

## Jumped into the Application Server..

<img width="658" height="375" alt="image" src="https://github.com/user-attachments/assets/f9b5106d-1e70-4984-ad8d-26d518d206bc" />

<img width="1304" height="175" alt="image" src="https://github.com/user-attachments/assets/44e2463a-73f3-49bb-b4f7-14f97681cf08" />
<img width="1289" height="492" alt="image" src="https://github.com/user-attachments/assets/fee5911f-c67c-41da-8f4e-b5d3d1a45f68" />
<img width="1261" height="369" alt="image" src="https://github.com/user-attachments/assets/46b74c51-2259-442f-88d7-96d97be56687" />

<img width="1283" height="546" alt="image" src="https://github.com/user-attachments/assets/715d6b60-3180-4458-849b-d88f2a67cd6a" />

## Added NAT Gateway in Spoke Vcn...

<img width="1284" height="521" alt="image" src="https://github.com/user-attachments/assets/868091cd-8362-49a7-8a8c-827e32943aec" />

<img width="1252" height="481" alt="image" src="https://github.com/user-attachments/assets/411ff92e-a9f2-44ed-a891-ff293b9c2310" />

## Now, installing the Application HTTP in the Amazon (Application Server)...

```
sudo dnf install httpd -y
```
```
httpd -v
```
<img width="810" height="592" alt="image" src="https://github.com/user-attachments/assets/2a8481e9-226a-4345-b936-746e236b0849" />

<img width="806" height="580" alt="image" src="https://github.com/user-attachments/assets/23a7cef2-1828-4a96-b217-49c1a35569ae" />

## TESTING..
```
telnet <application_server_ip> <Port_Number>
```
```
192.168.0.178 80
```
<img width="532" height="61" alt="image" src="https://github.com/user-attachments/assets/5ce8d431-e4b5-477c-912e-6485f4365e7f" />

```
 ssh -i/root/ssh-keys/private_key.pem opc@192.168.0.178
```


```
systemctl status firewalld
```
<img width="566" height="218" alt="image" src="https://github.com/user-attachments/assets/7371302c-b8a6-422f-a443-18a51150b92f" />

**The firewall is active. Now we will check if it is allowing HTTP by using...**

```
sudo firewall-cmd --list-all
```
<img width="441" height="193" alt="image" src="https://github.com/user-attachments/assets/5f6a2632-a41c-447b-9444-d6f8c960ef10" />

```
sudo firewall-cmd --permanent --add-service=http
```
```
sudo firewall-cmd --reload
```
```
sudo firewall-cmd --list-all
```
<img width="589" height="276" alt="image" src="https://github.com/user-attachments/assets/425573c0-511a-41f1-b1d9-e1af67b447d8" />

Now switching to the bastion_server and Checking it's working or Not...

```
telnet 192.168.0.178 80
```
<img width="578" height="160" alt="image" src="https://github.com/user-attachments/assets/5ec01860-3ee9-4bb2-a901-247d68abe695" />

```
sudo systemctl status httpd
```
<img width="584" height="84" alt="image" src="https://github.com/user-attachments/assets/5632dc84-c393-49b9-b05b-ca4d8c01dbb5" />

```
sudo systemctl start httpd
```
```
sudo systemctl enable httpd
```
```
sudo systemctl status httpd
```
<img width="567" height="299" alt="image" src="https://github.com/user-attachments/assets/000d982e-2cb1-4239-ac9f-ab27c527112c" />

```
sudo netstat -plan | grep ':80'
```
<img width="617" height="367" alt="image" src="https://github.com/user-attachments/assets/a94e5007-2174-4b0b-91af-13e8f89f1354" />

```
telnet 192.168.0.178 80
```
<img width="418" height="168" alt="image" src="https://github.com/user-attachments/assets/b86df85a-1dda-4cd6-bb4e-707fc3006768" />

## Finally, It's Connected...

# THANKYOU!












 