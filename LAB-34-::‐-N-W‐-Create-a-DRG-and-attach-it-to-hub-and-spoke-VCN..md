# Advanved Part of Networking ::- Creating a DRG and Attaching it to HUB and SPOKE VCN...

## Firstly, Creating Hub VCN & Spoke VCN...

We have Already have a Hub VCN named hub_vcn_manually. Now, we are creating a Spoke VCN...
<img width="1267" height="428" alt="image" src="https://github.com/user-attachments/assets/110cbd6a-b943-4dae-9c77-70042126794b" />

## Now, we are Creating a SPOKE VCN named spoke_vcn_manually in the Network_compartment...

<img width="397" height="134" alt="image" src="https://github.com/user-attachments/assets/f94dc532-1645-49f4-b169-be059cda8e8e" />
<img width="993" height="487" alt="image" src="https://github.com/user-attachments/assets/dcfa7e89-0fa9-4a8d-b0bf-03475b995c43" />
<img width="179" height="110" alt="image" src="https://github.com/user-attachments/assets/dff41d76-1a0b-461c-8a9f-412f939500f6" />
<img width="1132" height="458" alt="image" src="https://github.com/user-attachments/assets/fa0b7bb5-47f4-4f56-9ab4-7c5a85f027d7" />
<img width="1260" height="468" alt="image" src="https://github.com/user-attachments/assets/56528c22-ab77-4011-b6ea-3eef9ebe7643" />

Note::-
In this lab, I am using the Hub VCN mainly for the Public Subnet and creating the Private Subnet in the Spoke_VCN. If a Private Subnet already exists in the Hub VCN, I am removing it as part of this lab setup. This is the design being followed in my current practice; it is not a general OCI requirement that every Hub_VCN must have only a Public Subnet.

## Creating Private Subnet in the spoke_vcn_manually...
```
VCN >>> Spoke_vcn_manually >>> Subnets >>> Create Subnet
```
<img width="1223" height="499" alt="image" src="https://github.com/user-attachments/assets/c0fc331d-2c5b-451f-b2a9-18c35ea45f92" />
<img width="443" height="104" alt="image" src="https://github.com/user-attachments/assets/09655257-8213-4cb4-824e-896550d7d940" />
<img width="1287" height="427" alt="image" src="https://github.com/user-attachments/assets/817eb9b9-ac71-4fcb-a608-9fbdd941a96e" />
<img width="1358" height="400" alt="image" src="https://github.com/user-attachments/assets/fb3830f3-f6c7-4262-a3eb-2174de3f3a07" />
<img width="1318" height="197" alt="image" src="https://github.com/user-attachments/assets/3fbd5e7c-4407-4a17-bd03-d901f4b1c2fb" />
<img width="1327" height="387" alt="image" src="https://github.com/user-attachments/assets/20307775-687b-4674-acff-ab31dde9c47c" />
<img width="226" height="73" alt="image" src="https://github.com/user-attachments/assets/eb2f067f-1f54-4709-97b6-b6c272752f76" />

**CREATED..**
<img width="1282" height="499" alt="image" src="https://github.com/user-attachments/assets/f2e43b40-1ea7-4c80-bc0d-bbd20c7276bc" />

## Now, we are Creating Dynamic Routing Gateway (DRG).

<img width="1356" height="378" alt="image" src="https://github.com/user-attachments/assets/1909e722-b436-4248-868a-b0cf704cb77d" />
<img width="637" height="314" alt="image" src="https://github.com/user-attachments/assets/039710f2-9963-4667-b05a-b39d0265205e" />
<img width="974" height="404" alt="image" src="https://github.com/user-attachments/assets/7676cbb7-9296-4b2f-94fa-a3f04b62b0e4" />
<img width="396" height="97" alt="image" src="https://github.com/user-attachments/assets/0dc55055-6253-467b-890d-8d79a0757967" />

**Now, Creating VCN Attachments...**

**Creating attachment between hub_vcn_manually and DRG..**

<img width="1091" height="518" alt="image" src="https://github.com/user-attachments/assets/10d8ba39-0e54-4a1f-8c01-c9c30dd63c3e" />
<img width="933" height="444" alt="image" src="https://github.com/user-attachments/assets/5d26f990-fb3d-44c2-b496-621e4753c8fb" />
<img width="669" height="190" alt="image" src="https://github.com/user-attachments/assets/6ab1503b-e39a-4ba8-b2f4-0d6cc51c29f4" />
## VCN CIDR..
<img width="551" height="200" alt="image" src="https://github.com/user-attachments/assets/2d891edf-5f91-4f46-a752-84b81b0ce18b" />
<img width="289" height="70" alt="image" src="https://github.com/user-attachments/assets/9804f791-13cd-4463-8580-1bf6c672fedf" />

**Creating attachment between spoke_vcn_manually and DRG..**

<img width="957" height="370" alt="image" src="https://github.com/user-attachments/assets/e1f0cbe7-4e91-4ff3-96bb-ed1a99bd0b3f" />
## VCN CIDR..
<img width="779" height="403" alt="image" src="https://github.com/user-attachments/assets/c14d1b54-9ddf-4d91-86a6-a93d1c587f60" />
<img width="269" height="76" alt="image" src="https://github.com/user-attachments/assets/0e03d829-ac3e-4a1d-8f01-86206290c91c" />

## CREATED..

<img width="1317" height="548" alt="image" src="https://github.com/user-attachments/assets/9452b1ae-019e-4490-a0bc-6b8b6c4ed27d" />

# THANKYOU!
















