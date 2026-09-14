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




















