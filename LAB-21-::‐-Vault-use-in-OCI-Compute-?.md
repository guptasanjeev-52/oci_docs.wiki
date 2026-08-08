# VAULT....

OCI Vault is a secure service in oracle cloud Infrastructure that stores and manages sensitive information such as Encryption keys , passwords , certificates and secrets. It helps protect data by providing centralized and secure Key Management for cloud resources , including compute Instances.
** Secure place Where you can Keep your Things Safely,(No one can touch our access)**. **{Vault is used in storage services only}**

## Importance of OCI Vault.
 
1.) Protects sensitive information from unauthorized access.
2.) Provides Centralized management of encryption keys and Secrets.
3.) Helps Meet security and compliance requirements.
4.) Supports automatic Key rotation to improve security.
5.) Enables secure encryption for OCI services such as compute , Block volume , object storage and Databases.

## Advantages of OCI Vault.

**Enhanced security** :: safely stores Encryption keys and secrets.

**Centralized Management** :: Manage all keys and secrets from one place.

**Access Control** :: Integrates with OCI IAM to control who can access the vault.

**Automation key rotation** :: Reduces the risk of compromised Keys.

**High Availability** :: Keeps key available and protected across OCI.

**Easy Integration** :: Work Seamlessly with other OCI services.

**Compliance support** :: Helps organizations satisfy industry security standards.

## ENCRYPTION ::- It's Not an Human readable thing/language. It's an a machine language and main thing Machine can only Encrypt & Decrypt it.

## USE of VAULT in OCI.
 
   OCI compute uses Vault to securely manage Encryption keys and secrets required by applications and virtual machines.
  Instead of storing passwords or API keys directly on a compute instance , they can be securely stored in Vault and accessed only by the
  authorized users or applications. this improves security , reduces the risk of credential exposure and simplifies secret management across the 
  cloud environment.

## Steps to Create Vault in OCI..

**Step 1 ::- Open OCI Vault Service**

```
Burger menu >> Identity & Security >> Key Management >> Vault >> Create Vault
```
<img width="1329" height="497" alt="image" src="https://github.com/user-attachments/assets/cf9f13e6-c2d7-46ca-9168-50bf5c02540f" />

**Click on Create vault**..

<img width="527" height="512" alt="image" src="https://github.com/user-attachments/assets/1d4f0fb4-5472-4324-ab44-d6589475cc07" />

**Always Select compute and storage compartment**

<img width="600" height="349" alt="image" src="https://github.com/user-attachments/assets/6afeff0f-36bb-46d4-8608-f9038e41306a" />

**Now, fill up the following details.**

<img width="886" height="333" alt="image" src="https://github.com/user-attachments/assets/5431b3c7-7fd2-4ebd-9791-f89ddccf7637" />

**Now, Click on Create vault**

<img width="348" height="72" alt="image" src="https://github.com/user-attachments/assets/dc5cd2c1-a788-4774-a321-d48f24e4cfa0" />

***

## Creating Master encryption key...

```
Inside the Vault >> Go to Master Encryption Keys >> Click Create Key..
```
<img width="1060" height="543" alt="image" src="https://github.com/user-attachments/assets/fb0f17f0-4fb5-43df-8f13-7ba5de089f21" />

Select Compartment & Protection Mode and fill the Details...

**HSM** ::- Hardware Key..

**Software** ::- Soft key in OCI ( Always Used )

<img width="822" height="356" alt="image" src="https://github.com/user-attachments/assets/023a6bbc-02df-481d-81b8-c8785858c73a" />

<img width="870" height="78" alt="image" src="https://github.com/user-attachments/assets/92d40a94-6a5e-4343-8b12-1cf1f15b5a6f" />

**Select Algorithm and Length and click Create Key**

<img width="642" height="214" alt="image" src="https://github.com/user-attachments/assets/4e8850cc-3a20-4012-9d8d-9e883c79bb73" />

<img width="619" height="193" alt="image" src="https://github.com/user-attachments/assets/a939ef24-1cf8-49d3-9d9f-2b63639c34a8" />

<img width="1268" height="473" alt="image" src="https://github.com/user-attachments/assets/f1dc9199-590c-4812-a51b-f416cc567d97" />

<img width="220" height="66" alt="image" src="https://github.com/user-attachments/assets/50d289aa-2f7f-4d61-b5bc-918d236ad20e" />

<img width="986" height="424" alt="image" src="https://github.com/user-attachments/assets/da4d02e2-e227-4ae9-9f22-d51742f29c04" />

# THANKYOU!








