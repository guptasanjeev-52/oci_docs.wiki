# CIDR
**CIDR (Classless Inter-Domain Routing)** is a modern IP addressing method used to allocate IP addresses efficiently and improve internet routing. Before CIDR was introduced, IP addresses were divided into fixed classes such as Class A, Class B, and Class C. This class-based system often led to a large waste of IP addresses because organizations received more addresses than they actually needed.
CIDR solves this problem by allowing networks to be created in different sizes according to actual requirements. It uses a slash (/) notation after the IP address, such as** 10.0.0.0/8 or 192.168.1.0/24.** The number after the slash indicates how many bits are used for the Network ID, while the remaining bits are available for Host IDs.

For example::-
**10.0.0.0/8**
8 bits are used for the Network ID.
24 bits are used for Host IDs.
This creates a very large network with millions of IP addresses.

**192.168.1.0/24**
24 bits are used for the Network ID.
8 bits are used for Host IDs.
This network contains 256 IP addresses.
**CIDR** helps network administrators design networks more efficiently, reduce IP address wastage, and simplify routing tables. It is widely used in modern networking, cloud computing, and internet infrastructure.
CIDR is a flexible and efficient IP addressing technique that allows networks to be divided according to specific needs. It reduces the wastage of IP addresses, improves routing efficiency, and makes network management easier. For these reasons, CIDR has become a fundamental part of modern computer networking.

# IP SUBNETTING...
**IP Subnetting** is a networking technique used to split a large network into smaller subnetworks. It helps in better IP address management, improves network performance, increases security, and allows efficient use of available IP addresses. It is widely used in enterprise networks, data centers, and cloud environments.

## IP Subnetting with MXTOOLbox...

OPEN This Website and in search bar give RFC 1918 Private IP...
```
10.0.0.0
```
https://mxtoolbox.com/subnetcalculator.aspx?utm_term=&utm_campaign=RTB+-+DNS+-+Generic&utm_source=adwords&utm_medium=ppc&hsa_acc=2278553980&hsa_cam=41004560&hsa_grp=79684886794&hsa_ad=374941821534&hsa_src=g&hsa_tgt=aud-532727837993:dsa-797041639673&hsa_kw=&hsa_mt=&hsa_net=adwords&hsa_ver=3&gad_source=1&gad_campaignid=41004560&gbraid=0AAAAAD_qKmehhY7a5uGU01MvbfPD8oct3&gclid=CjwKCAiA3L_JBhAlEiwAlcWO50zd9hvbZlEIplkug4ylpSODdKAYWforWDe_4yfQd8ajgziehB79qxoC2EAQAvD_BwE

<img width="971" height="489" alt="image" src="https://github.com/user-attachments/assets/adf95388-b711-4866-91b2-ed482cd6322c" />

CLICK ON DROPDOWN MENU...
<img width="366" height="535" alt="image" src="https://github.com/user-attachments/assets/e5f7c061-0e2f-46d2-9258-69be919244bc" />

Now we will click on **/28 16 IPs**
<img width="934" height="456" alt="image" src="https://github.com/user-attachments/assets/6fae1036-5233-4544-abae-1c9ce29ead0d" />

Spliting (**subnet into subnets**)

### First Network 10.0.0.0/24
<img width="875" height="448" alt="image" src="https://github.com/user-attachments/assets/18271248-e75a-4478-9853-cdb95e9fc4aa" />


### second Network 10.0.1.0/24
<img width="949" height="458" alt="image" src="https://github.com/user-attachments/assets/c4993933-3c6a-47f2-a3cf-54e73a900e70" />

## There are 255 networks in this subnets
### 10.0.0.0/24 , 10.0.1.0/24 , 10.0.2.0/24 , 10.0.3.0/24 , 10.0.4.0/24 , 10.0.5.0/24 
     each Network consist of 255 IPs

# THANKYOU!






