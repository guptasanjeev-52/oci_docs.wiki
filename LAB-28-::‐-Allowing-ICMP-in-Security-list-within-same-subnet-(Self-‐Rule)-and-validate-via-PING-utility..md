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



Now try ping in amazon_server which also works...







