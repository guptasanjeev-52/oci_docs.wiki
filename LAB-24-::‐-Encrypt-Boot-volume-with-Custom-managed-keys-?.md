# Encrypting Boot Volume

**Login to the OCI Console**... 

```
Burger menu > Storage > Block Storage > Boot Volumes...
```
<img width="1335" height="556" alt="image" src="https://github.com/user-attachments/assets/86323247-242d-44cb-b54d-41d77dbdf197" />

<img width="1357" height="517" alt="image" src="https://github.com/user-attachments/assets/37ddd761-b7e4-4095-9029-62d671bb6f76" />

**Click on the three dots Actions menu of the specific boot volume and click Assign master encryption key**

<img width="332" height="462" alt="image" src="https://github.com/user-attachments/assets/2602854b-e63f-46a3-a283-cdb37dca75ea" />

**BEFORE**...

<img width="731" height="60" alt="image" src="https://github.com/user-attachments/assets/7877ed75-b34c-4c71-a314-c291ce6d654b" />

**Select Vault compartment, Vault, Master encryption key compartment, and Master encryption key then click Assign**

<img width="1084" height="287" alt="image" src="https://github.com/user-attachments/assets/1bc8ba4a-7c4d-40b4-a851-60b10e1a9f0d" />

**Here we get policy error. We need to assign policy for this service.**

<img width="1037" height="87" alt="image" src="https://github.com/user-attachments/assets/5f48d0a2-e8f3-4d25-9ed4-84f89d804e53" />

**Assign policy**::-

```
Go to identity & security → policies >> Select compartment >> Click on create policy...
```
<img width="1307" height="521" alt="image" src="https://github.com/user-attachments/assets/865e3244-b680-43db-ad32-1829f19ce68e" />

To fix this go to policy creation and click Create Policy and fill in the details..
```
Allow service block storage to use keys in compartment < Your_Compartment_Name >
```

<img width="1328" height="523" alt="image" src="https://github.com/user-attachments/assets/5349c265-0ce0-4f42-99e1-98f43bb57ecd" />

After Assigning policy we will be able to assign encryption key to boot volume...

Again Assign Master Encryption Key >> Select Vault And Master Encryption Key >> Click Assign.

**Key is Assign successfully to Boot Volume **

<img width="678" height="318" alt="image" src="https://github.com/user-attachments/assets/533b686b-5d49-4532-be8f-7d6b6ba4df15" />

# THANKYOU!











