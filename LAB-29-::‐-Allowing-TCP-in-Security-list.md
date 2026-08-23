# ## Step by step...

```
Burger menu >>> Networking >>> Virtual cloud networks >>> VCN (hub-vcn) >>> Security.
```
<img width="622" height="386" alt="image" src="https://github.com/user-attachments/assets/68a112e3-e002-4643-9139-cad885595136" />
<img width="1123" height="446" alt="image" src="https://github.com/user-attachments/assets/d65faf12-b44b-4892-b307-33ae33aea4c0" />
<img width="1330" height="504" alt="image" src="https://github.com/user-attachments/assets/faed5719-9eb4-44b0-8ba6-798e3c139b58" />

**Default Given by OCI**

<img width="606" height="462" alt="image" src="https://github.com/user-attachments/assets/9248b2ac-3dc7-4f50-8570-7153dbe02ca6" />

**Security Rules..**

<img width="1284" height="455" alt="image" src="https://github.com/user-attachments/assets/43553920-d6f8-40fb-84a2-8aa2920f47b4" />

<img width="1318" height="329" alt="image" src="https://github.com/user-attachments/assets/e5c11db8-6fc6-4901-8184-da12fb80a74b" />

***

### First we will delete the Ingress Rule allowing TCP in our Default Security to check the Results...

Click on the three dot Actions menu available in TCP rule container and **click Remove**

<img width="1284" height="476" alt="image" src="https://github.com/user-attachments/assets/88e52ca2-5b70-4dc9-a445-fb99d532f096" />
<img width="620" height="259" alt="image" src="https://github.com/user-attachments/assets/9dd82271-7807-45bb-b56c-4bf27090d714" />

<img width="1295" height="365" alt="image" src="https://github.com/user-attachments/assets/0c768456-0b3f-4fbd-a1e2-85538150f666" />

## Now when will try to login in PUTTY its showing an ERROR....

<img width="700" height="344" alt="image" src="https://github.com/user-attachments/assets/3cec88d0-fcd2-4477-8f13-3b0691084215" />

152.56.172.163/32
## Now lets allow TCP connection over Port 22 but we will add our self Public IP [What Is My IP Address]
(https://whatismyipaddress.com/)

<img width="839" height="487" alt="image" src="https://github.com/user-attachments/assets/9519ff2b-bdd6-4686-a613-365e6f59370b" />

## Now we Have to create a new Ingress Rule and add our specific IP by adding /32 in last of IP Address...

**Create Ingress Rule**

<img width="1317" height="531" alt="image" src="https://github.com/user-attachments/assets/2a8e9ec7-cb79-42ae-807e-8d1d8d57911f" />

<img width="1295" height="545" alt="image" src="https://github.com/user-attachments/assets/bc6c7802-d98c-48c6-81f1-4962985e4444" />

## Now we will lets Check Back by logging in Putty...

<img width="651" height="308" alt="image" src="https://github.com/user-attachments/assets/3bf880d7-1dc1-4ab0-b670-15f6395593f0" />

# THANKYOU !










