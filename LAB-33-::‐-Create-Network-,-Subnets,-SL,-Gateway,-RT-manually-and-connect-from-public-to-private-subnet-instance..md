# Creating & Configuring Network Manually...

## Earlier I worked with an automatically configured Network. In this lab, I created and configured the comnplete network manually, which helped me Understand the role and dependancy of each networking component...

## Through this lab, I had learned steps to create the network connectivity and security How the process work together...

## In Real world (Industries) Always create the VCN MANUALLY level only for the Security Reasons...

**Steps to run the Network smoothly is...**

```
Security List >>> Gateway >>> Route table.
```
### Firstly we are Deleting old VCN in which I was working Earlier...

<img width="1314" height="503" alt="image" src="https://github.com/user-attachments/assets/f33635dd-4110-4645-a268-c009532020b9" />
<img width="1078" height="542" alt="image" src="https://github.com/user-attachments/assets/51bfc27a-e571-4c47-8cba-ef6c2bb934a6" />
<img width="1067" height="546" alt="image" src="https://github.com/user-attachments/assets/e4ef86f4-0a6c-4174-b750-66c7c5736c1f" />

## In Back I had deleted the instance & all other resources so it is easily Deleting...

## Successfully Deleted NO VCN is their in the Network Compartment..
<img width="1286" height="467" alt="image" src="https://github.com/user-attachments/assets/b87f8575-2292-4887-810a-929e76ce186c" />

## Now, lets Create the VCN manually...

```
Burger menu > Networking > Virtual Cloud Networks
```
<img width="424" height="214" alt="image" src="https://github.com/user-attachments/assets/98ce7287-de2c-4fdb-b4a3-f5205bba6506" />
<img width="110" height="65" alt="image" src="https://github.com/user-attachments/assets/2c5e1cdd-efa1-4d91-99f4-00bf2823860e" />

<img width="1057" height="520" alt="image" src="https://github.com/user-attachments/assets/959bf08c-efb2-4ea5-8aa2-f61c75dc87c9" />
<img width="145" height="79" alt="image" src="https://github.com/user-attachments/assets/409ecc28-7a4f-4adf-bff4-738081f86219" />

## VCN Created Successfully...
<img width="1235" height="453" alt="image" src="https://github.com/user-attachments/assets/875d6589-55a0-4c6e-b8a2-e65fc9e698bc" />

## Now, Creating the Subnets Step-by-step BOTH (PUBLIC // PRIVATE)

## Firstly Creating PUBLIC SUBNET...

<img width="1037" height="521" alt="image" src="https://github.com/user-attachments/assets/f1634161-e2ed-41f2-ba78-187908d551ae" />
<img width="406" height="109" alt="image" src="https://github.com/user-attachments/assets/bfe68b27-fd9e-4acf-baa0-4ffec05a183b" />

<img width="1299" height="402" alt="image" src="https://github.com/user-attachments/assets/717a21a6-99d1-4de5-aca2-793bff20d5b2" />

**Default Route Table will be Later on...**

<img width="1291" height="366" alt="image" src="https://github.com/user-attachments/assets/514163b6-4e8d-4805-a542-3320ffef0875" />

**We are creating Public subnet so we are selecting Public subnet...**

<img width="1325" height="198" alt="image" src="https://github.com/user-attachments/assets/4f2c13d2-09da-4d84-adbe-97380c39016a" />

**Security List we will Provide Manually we will create it...**

<img width="1298" height="397" alt="image" src="https://github.com/user-attachments/assets/1e13ed0d-6672-47cf-8b9b-e87997479abf" />
<img width="255" height="62" alt="image" src="https://github.com/user-attachments/assets/57e7402e-23dd-4fd3-afe5-0aa1aa4c4925" />

## Secondly Creating PRIVATE SUBNET...

<img width="1338" height="404" alt="image" src="https://github.com/user-attachments/assets/285ced47-c574-4c17-9959-314cfacc5b70" />

**Default Route Table will be Later on**

<img width="1318" height="444" alt="image" src="https://github.com/user-attachments/assets/aaf15c59-09e9-4a60-a6e9-e5ef4689340a" />

**Here We are creating Private subnet so we are selecting Private subnet..**

<img width="1325" height="184" alt="image" src="https://github.com/user-attachments/assets/20095e90-86a1-484b-b59b-4e652b7252b3" />

**Security List we will Provide Manually we will create it..**

<img width="1275" height="393" alt="image" src="https://github.com/user-attachments/assets/423f144f-4982-4cf5-9f1d-4d0d2a336be4" />
<img width="226" height="66" alt="image" src="https://github.com/user-attachments/assets/5db0d0ec-5613-4491-b26f-20bb5caf44bf" />

## Both Subnets are Created Successfully...

<img width="1290" height="392" alt="image" src="https://github.com/user-attachments/assets/543563fc-cdee-43d7-9151-052a7a7f0a8c" />

## Now Creating the Custom Security List Step-by-Step for Both the Subnets...

## For Public Subnet...

**In Hub Network Compartment Only..**

<img width="1317" height="496" alt="image" src="https://github.com/user-attachments/assets/3d0c6aee-1fcb-480a-a3f2-b071badd2520" />
<img width="421" height="115" alt="image" src="https://github.com/user-attachments/assets/057fff42-346f-405d-8454-9cabf3e3d791" />

<img width="1103" height="268" alt="image" src="https://github.com/user-attachments/assets/1eff9575-6793-45f9-ade5-816cb5401ff1" />
<img width="278" height="102" alt="image" src="https://github.com/user-attachments/assets/35803775-3cf6-4b69-9c13-75f36218b8f8" />

## Providing the INGRESS / EGRESS Rule..

<img width="1290" height="408" alt="image" src="https://github.com/user-attachments/assets/6c57f953-1260-4c9a-8072-21a6b6924bd6" />

<img width="1055" height="465" alt="image" src="https://github.com/user-attachments/assets/f38dc39b-c5c3-4179-a218-0ec0c12842e7" />
<img width="1347" height="487" alt="image" src="https://github.com/user-attachments/assets/6f562565-07a5-4c2f-be59-2ce67fddfd84" />
<img width="1279" height="384" alt="image" src="https://github.com/user-attachments/assets/a2ada675-b0a7-43f6-a9f9-6f70e580cd94" />

<img width="1330" height="397" alt="image" src="https://github.com/user-attachments/assets/fce8b091-cbcf-4c4e-840e-467a310c368d" />

<img width="1333" height="416" alt="image" src="https://github.com/user-attachments/assets/156a7407-cfbc-4eb7-8528-59c272a627b1" />
<img width="1331" height="406" alt="image" src="https://github.com/user-attachments/assets/7853b9b1-e839-401e-a0dc-f8c76f2b4824" />
<img width="1303" height="430" alt="image" src="https://github.com/user-attachments/assets/a43067af-7d67-4dbb-8e98-782e1cf1c58c" />

## For Private Subnet...

**In Hub Network Compartment Only..**

<img width="1296" height="472" alt="image" src="https://github.com/user-attachments/assets/23f0585f-c687-4002-bbe8-635ac2b33580" />
<img width="410" height="129" alt="image" src="https://github.com/user-attachments/assets/93b158dc-85ed-40d2-90a9-2d9fa889e740" />

<img width="1033" height="247" alt="image" src="https://github.com/user-attachments/assets/2e1cd912-b33e-4723-b941-ebfb7b8ecd91" />
<img width="296" height="108" alt="image" src="https://github.com/user-attachments/assets/78df28fa-b55a-478a-9238-ebd37b5d1766" />

## Providing the INGRESS Rule.

<img width="1272" height="346" alt="image" src="https://github.com/user-attachments/assets/462a8df6-9bc6-424d-bccf-a6986592a11d" />

<img width="1301" height="340" alt="image" src="https://github.com/user-attachments/assets/f4ba4c1e-e1cc-4d69-a64c-3cb44f1381ed" />
<img width="1324" height="393" alt="image" src="https://github.com/user-attachments/assets/83d91df7-196e-47df-9802-0657d35f7e2b" />
<img width="1258" height="426" alt="image" src="https://github.com/user-attachments/assets/f7a84dac-bc17-4e68-8b35-421724bb4a77" />

<img width="1324" height="451" alt="image" src="https://github.com/user-attachments/assets/acee53f0-0420-4b21-975e-0ea3773a6481" />

## Now, Adding Security Lists Step-by-Step to the subnets..

 **Firstly Into the Public Subnet..**
```
Burger menu >>> Networking >>> Virtual Cloud Networks >>> VCN >>> Subnets >>> public_subnet >>> Security >>> Add Security List.
```
<img width="1293" height="513" alt="image" src="https://github.com/user-attachments/assets/dd9da247-d963-4bbd-87ff-ae694d5d9d2e" />
<img width="170" height="64" alt="image" src="https://github.com/user-attachments/assets/04a069a8-d1d3-43e6-ad42-703887f89852" />
<img width="1275" height="321" alt="image" src="https://github.com/user-attachments/assets/9efa0f4a-8f25-438d-975c-3ab6982379b4" />
<img width="266" height="95" alt="image" src="https://github.com/user-attachments/assets/c88f6933-6c65-4036-bf7e-9e3a3137d9b0" />
<img width="1277" height="504" alt="image" src="https://github.com/user-attachments/assets/8e3facf0-0fa7-4f3b-be6c-45c8e2808ab4" />

**Now, we are Removing Default security list...**
<img width="1271" height="377" alt="image" src="https://github.com/user-attachments/assets/9ba7d343-9419-43e8-b38a-9b7d375a6284" />
<img width="1324" height="479" alt="image" src="https://github.com/user-attachments/assets/647c1731-febf-43d0-8ed7-496b32e7a4d1" />

**Secondly Into the Private Subnet..**
```
Burger menu >>> Networking >>> Virtual Cloud Networks >>> VCN >>> Subnets >>> private_subnet >>> Security >>> Add Security List.
```
<img width="1279" height="518" alt="image" src="https://github.com/user-attachments/assets/35a04de3-abc0-479a-85fa-d30bd9238add" />
<img width="218" height="73" alt="image" src="https://github.com/user-attachments/assets/bce1bce2-1388-4f24-a7ab-09329f0cb5f8" />
<img width="1313" height="347" alt="image" src="https://github.com/user-attachments/assets/24840fcf-76f9-4c4b-b28e-dea09256caf5" />
<img width="269" height="94" alt="image" src="https://github.com/user-attachments/assets/718b3bbc-cea8-45e0-8fcc-e4866ffb4b1e" />
<img width="1314" height="543" alt="image" src="https://github.com/user-attachments/assets/4f8a5022-7acd-4b8b-9d39-28a97137d070" />

**Now, we are Removing Default security list...**
<img width="1302" height="385" alt="image" src="https://github.com/user-attachments/assets/bf7ea7a7-e1e6-466e-b9e3-4facc65085e6" />
<img width="1310" height="542" alt="image" src="https://github.com/user-attachments/assets/36fca871-4447-4a48-a94d-949624daa97d" />

## Second Step...(GATEWAY)

        A Gateway is used to connect a network to another network or to an external network. In OCI different types of gateways are used
         for different purposes. A gateway works like a DOOR or ENTRY/EXIT point for network traffic. It decides where the traffic should go based on the         
          routing tables...

## INTERNET GATEWAY ::- It's Connecting for sending and receiving the Traffic.  No. of servers can connect the internet with the help of the internet gateway with the help of Route Table.. It's always created on the Subnet level...
 we always allow the Internet access connection to the PUBLIC SUBNET LEVEL Only...

## Now , Creating the Internet Gateway...

```
Burger menu >>> Networking >>> Virtual Cloud Networks >>> VCN >>> Gateways >>> Internet Gateways >>> Create Internet Gateway.
```
<img width="1276" height="504" alt="image" src="https://github.com/user-attachments/assets/6e0b55d9-754d-4652-9dc1-9d79a1305622" />
<img width="1268" height="418" alt="image" src="https://github.com/user-attachments/assets/3a63262d-19d3-4e9f-96a6-3f6fda5c8541" />
<img width="221" height="65" alt="image" src="https://github.com/user-attachments/assets/4be3df15-cb79-4f3e-a7b8-28c0dd84f01c" />
<img width="941" height="269" alt="image" src="https://github.com/user-attachments/assets/e96ad1b6-085c-4e2c-a08e-955e4dce1538" />
<img width="322" height="95" alt="image" src="https://github.com/user-attachments/assets/c1f633a5-cbeb-4704-96b0-ea51efe8ee68" />

**CREATED**
<img width="1275" height="352" alt="image" src="https://github.com/user-attachments/assets/46c7e2b7-d027-4583-8bd0-037475278073" />

## Third Step...(ROUTING)

        Route Table is always Created on the Subnet level only..[Always on the PRIVATE SUBNET LEVEL ONLY..]
    Routing means deciding where Network traffic should go from one Place to Another..
    Each route table contains rules has mainly two important things...

   **Destination CIDR** ::- where the traffic needs to go. [ 0.0.0.0/0 ]
   **Target **::- Through which gateway or network resource the traffic should be spent. [ INTERNET GATEWAY ] 

<img width="1296" height="518" alt="image" src="https://github.com/user-attachments/assets/464921b0-1b9b-4ab1-8ba4-405721729f58" />
<img width="441" height="101" alt="image" src="https://github.com/user-attachments/assets/2715a9d4-846e-44b4-9300-87212d9c0f0c" />

<img width="1292" height="452" alt="image" src="https://github.com/user-attachments/assets/af82255c-799a-4fa2-bcde-26dcfe115512" />
<img width="1354" height="407" alt="image" src="https://github.com/user-attachments/assets/860a7022-15c3-4be8-a8e4-2f20f06dc1b8" />
<img width="1307" height="375" alt="image" src="https://github.com/user-attachments/assets/a20702ae-4b88-4ae4-a850-67689e9c1b96" />
<img width="188" height="72" alt="image" src="https://github.com/user-attachments/assets/23b9a3f1-9f3a-4deb-a0d7-a357aaad6b76" />

<img width="1278" height="443" alt="image" src="https://github.com/user-attachments/assets/923b8dc6-2946-4325-a257-a39442e767a2" />

## Associating the ROUTE table with the Public Subnet...

```
Burger menu >>> Networking >>> Virtual Cloud Networks >>> VCN >>> Subnets >>> public_subnet >>> Actions >>> Edit.
```
<img width="1321" height="451" alt="image" src="https://github.com/user-attachments/assets/8b7c5fb4-4f8f-41bf-ba27-742d2ab234cf" />
<img width="1090" height="539" alt="image" src="https://github.com/user-attachments/assets/e352e739-59f7-4446-af38-ef4022b975ba" />
<img width="599" height="80" alt="image" src="https://github.com/user-attachments/assets/02779bdd-e9ed-47a5-9162-ff965490fd3f" />

## Now Creating Private & Public Instance...

<img width="1287" height="533" alt="image" src="https://github.com/user-attachments/assets/c0fae3ae-eafb-4a91-ae7e-e6543e882916" />

**LOG IN BASTION SERVER**

<img width="524" height="141" alt="image" src="https://github.com/user-attachments/assets/41c668f6-5373-4d43-8d73-5e10a2b956a8" />

<img width="546" height="204" alt="image" src="https://github.com/user-attachments/assets/f5aed6f4-b3cf-4f7c-a079-d20f429f25e8" />

<img width="756" height="401" alt="image" src="https://github.com/user-attachments/assets/27f0ba31-8823-40d6-ad17-4e61b9836641" />

<img width="923" height="723" alt="image" src="https://github.com/user-attachments/assets/ade82390-82a9-40bd-89bd-2288b1a72c7c" />

SUCCESFULL..

<img width="645" height="73" alt="image" src="https://github.com/user-attachments/assets/69de6870-b5e0-4b4e-ac0e-df35b72d9a9d" />

# THANKYOU!





















  
  