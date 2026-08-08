# Encrypting Bucket...

**Login to the OCI Console**...

```
Burger menu > Storage > Object Storage & Archive Storage > Buckets
```
<img width="1329" height="425" alt="image" src="https://github.com/user-attachments/assets/495f7060-8241-4898-aa4b-19af697b1838" />

**DETAILS**...

<img width="1313" height="517" alt="image" src="https://github.com/user-attachments/assets/ea5c6a8d-f194-422d-95da-561f61ab76c0" />

**On the details page find Encryption key and click Assign key**

<img width="631" height="45" alt="image" src="https://github.com/user-attachments/assets/c7a190e9-0283-4dfc-b8f1-f92546f3ea24" />

**Select Vault compartment, Vault, Master encryption key compartment, and Master encryption key then click Assign**

<img width="1056" height="522" alt="image" src="https://github.com/user-attachments/assets/c4fbdc48-01da-48e0-a439-aafa2a7bdfca" />

**If you encounter an error like shown in below snapshot then you will again need to add a policy statement**

<img width="547" height="73" alt="image" src="https://github.com/user-attachments/assets/695a86ce-7646-495c-8dcd-e86a55be5832" />

Assign policy::-

```
Go to identity & security → policies >> Select compartment >> Click on create policy...
```
To fix this go to policy creation and click Create Policy and fill in the details..
IN the existing policy statements...
```
Allow service objectstorage-us-ashburn-1 to use keys in compartment <Your_Compartment_Name>
```
<img width="1069" height="536" alt="image" src="https://github.com/user-attachments/assets/0c87d89f-027d-4a1f-b1dc-2219c622cf25" />

<img width="1040" height="533" alt="image" src="https://github.com/user-attachments/assets/e128b8a1-9387-40a6-ad5e-e6542ee6bc98" />

After Assigning policy we will be able to assign encryption key to object storage bucket...

Again Assign Master Encryption Key >> Select Vault And Master Encryption Key >> Click Assign.

**Our Key is Assign successfully to Object Storage Bucket**

<img width="672" height="154" alt="image" src="https://github.com/user-attachments/assets/c6c0ba37-f4f2-4807-9a8d-cea3171f0eff" />

# THANKYOU!







