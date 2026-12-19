# firstly , Creating Two instancs in OCI...Then connecting step by step the instance in a putty and run below Command...

## Step by step...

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

## Main thing For (Connecting we always need PRIVATE IP) // (Login we always need PUBLIC IP)...

So, Connect the Private IP to the putty server...

Take it to the Root Level and then Run The Below Command to Know the Both Host IP's..

1st Instance...
```
hostname -i
```
<img width="652" height="335" alt="image" src="https://github.com/user-attachments/assets/c3a2a352-fbaf-438b-bac3-d3103a9f59ab" />

2nd Instance...
```
hostname -i
```
<img width="596" height="271" alt="image" src="https://github.com/user-attachments/assets/db61c621-a7bb-4a3a-89c5-2d8a6383b48f" />

## Now, Try to ping one instance to another instance in the same subnet...

```
ping (host IP)
```
### Run the PING Command from bastion_server1 to amazon_server. The packet Reaches the server but it is Dropped by the Ingress rule...
    So, the PING Fails...

<img width="1233" height="366" alt="image" src="https://github.com/user-attachments/assets/5e60253e-ee4f-4462-903a-9ceda9ebae27" />

### Now we will Run the PING Command from amazon_server to confirm that Communication is working. The reply is received because the firewall Tracks the        Active connection....

<img width="1281" height="345" alt="image" src="https://github.com/user-attachments/assets/d4aae1a0-1f84-4167-acde-dae5f5b09ce7" />

***

## **Enable Stateless in default Egress Rules for ICMP**

When we enable stateless in default egress rules then we will see that even if we run ping in both terminal we will not see ping working.

To enable Stateless click on actions menu of particular egress rule and click edit then enable Stateless and click Save changes..

<img width="1101" height="530" alt="image" src="https://github.com/user-attachments/assets/175623d2-8b92-4d5b-b8e9-87c0e9c48cdd" />
<img width="1308" height="313" alt="image" src="https://github.com/user-attachments/assets/e6348bb6-710a-4faf-9519-f8c6443724c4" />

## Testing in putty...Now ping again first run in bastion_server1 it fails

<img width="1233" height="366" alt="image" src="https://github.com/user-attachments/assets/e1aac271-163b-4728-b9c7-7501fc529034" />

## Second Try to ping in amazon_server which also fails because we fixed the loophole by enabling stateless

<img width="1222" height="368" alt="image" src="https://github.com/user-attachments/assets/872f736f-17fc-41e3-8f77-bfdcb65460fd" />

***

## Enable Stateless Ingress & Stateless Egress Rules for ICMP...

**Deleting Egress Rule and ICMP Ingress rule and checking the Ping command**

First lets remove all ingress and egress rules associated with ICMP to make the interface clean (but don't touch the default TCP ingress rule)

<img width="1282" height="399" alt="image" src="https://github.com/user-attachments/assets/712d6e0d-165e-4325-b1e3-775ba0b2d8a8" />
<img width="1267" height="360" alt="image" src="https://github.com/user-attachments/assets/7ba7d50e-b084-4b25-ab23-56fadc602ada" />

**Copying the CIDR from the public subnet**

<img width="726" height="525" alt="image" src="https://github.com/user-attachments/assets/3f2f3a60-eb02-4140-8ad0-25038d37af0b" />

**INGRESS RULE**

<img width="1325" height="534" alt="image" src="https://github.com/user-attachments/assets/3986a5f5-3ffb-4347-84a6-0bf6a21d7169" />

<img width="1303" height="289" alt="image" src="https://github.com/user-attachments/assets/0e8abc5c-e00a-4ad6-8449-b7f1e765dc2a" />

**EGRESS RULE**

<img width="1331" height="527" alt="image" src="https://github.com/user-attachments/assets/3505ea26-db46-4dd3-b660-9962c60f4f58" />

<img width="1306" height="395" alt="image" src="https://github.com/user-attachments/assets/7c1a2ac4-5030-4e67-afc0-6bbfaf12b847" />

Now lets ping again first run in bastion_server1 it works...

<img width="1225" height="370" alt="image" src="https://github.com/user-attachments/assets/1dc4e10d-bca3-4070-9dd3-e4909ba35d55" />

Now try ping in amazon_server which also works...

<img width="1217" height="380" alt="image" src="https://github.com/user-attachments/assets/39a01c1c-e55c-4426-95da-dc94939ad80c" />

***

## Enable Stateful Ingress & Stateful Egress Rules for ICMP

In Both the Rule just Disable the Stateless...

<img width="1073" height="513" alt="image" src="https://github.com/user-attachments/assets/57eee8e9-8647-44e1-ba08-d1f903b59dac" />
<img width="1276" height="246" alt="image" src="https://github.com/user-attachments/assets/0a943e22-970d-4ab3-92fd-c72bd639d1ce" />


<img width="1064" height="533" alt="image" src="https://github.com/user-attachments/assets/b51646ba-ffd2-45c0-bf1d-8a0cca91551b" />
<img width="1291" height="377" alt="image" src="https://github.com/user-attachments/assets/d19ec4f3-f884-45d3-9753-9bca4720bcb5" />


Now lets ping again first run in bastion_server1 it works...

<img width="1242" height="385" alt="image" src="https://github.com/user-attachments/assets/a3231bf0-ba0b-43f1-ae4a-af4f4ff341cd" />

Now try ping in amazon_server which also works...

<img width="1245" height="390" alt="image" src="https://github.com/user-attachments/assets/3096179b-1741-425a-8d34-0801da0f9a58" />

***

## Stateful Ingress Only...Deleting the egress rule for ICMP...

<img width="1323" height="397" alt="image" src="https://github.com/user-attachments/assets/03673308-9265-41cb-a9b4-e1186d481683" />
<img width="1292" height="370" alt="image" src="https://github.com/user-attachments/assets/40dfe1b7-e832-4fc1-b24b-3d35f7c34cf9" />

<img width="656" height="407" alt="image" src="https://github.com/user-attachments/assets/31b9ee26-9558-4c6f-8483-dec10257d888" />

**Both first & second server fails...**

<img width="1240" height="400" alt="image" src="https://github.com/user-attachments/assets/4a23e64a-7c2c-4fe3-945a-c0d85702eda6" />

***

## Stateless Ingress Only...Deleting the egress rule for ICMP...

<img width="1073" height="525" alt="image" src="https://github.com/user-attachments/assets/f509d7f2-ba82-4666-b31b-d051f059e058" />

<img width="1286" height="435" alt="image" src="https://github.com/user-attachments/assets/81012bbc-189e-477b-85f7-48dd4003cb2c" />

<img width="1286" height="386" alt="image" src="https://github.com/user-attachments/assets/1845e3f9-5daf-4f7d-9ce3-6bad6b267969" />

**Now lets ping again first run in bastion_server1 it fails**

<img width="1263" height="340" alt="image" src="https://github.com/user-attachments/assets/4e9059a3-4734-4588-a6ea-6fef2e3a9026" />

**Now try ping in amazon_server which also fails**

<img width="1254" height="334" alt="image" src="https://github.com/user-attachments/assets/cfcfc91f-52b2-4eb7-ad09-dbd9008501af" />

## Both Server Running Successfully.

# THANKYOU!




















