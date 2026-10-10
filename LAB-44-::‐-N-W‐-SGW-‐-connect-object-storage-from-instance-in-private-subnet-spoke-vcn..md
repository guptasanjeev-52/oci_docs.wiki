# Service Gateway,,
An OCI Service Gateway allows resources in a private subnet to access supported Oracle Cloud Infrastructure (OCI) services without using the public internet.

From an application server in the private subnet, if we need to upload files to Object Storage but we generally don't want its traffic going through the public internet. In that case we use a service gateway. We attach the gateway to the route table, similar to attaching a NAT Gateway.

**In case of NAT Gateway the connection flows from:**

**Private Instance --> NAT Gateway --> Internet**

**In case of Service Gateway the connection flows from:**

**Private Instance --> Service Gateway --> Object Storage**

An OCI Service Gateway provides private connectivity from resources in a VCN to supported Oracle services (eg: Object Storage) without requiring traffic to traverse the public internet. The private subnet's route table directs traffic destined for Oracle services to the Service Gateway, while security rules control whether that traffic is permitted...

## Firstly, Creating Service Gateway..

```
Burger menu > Networking > Virtual cloud networks > Spoke VCN > Gateways > Service Gateways
```
<img width="1322" height="424" alt="image" src="https://github.com/user-attachments/assets/5db7013b-bd12-4169-8117-46258dd35ea3" />
<img width="464" height="99" alt="image" src="https://github.com/user-attachments/assets/4ae4c51e-0eca-4a22-81da-5281a8395fa1" />
<img width="1043" height="504" alt="image" src="https://github.com/user-attachments/assets/8a215146-ad37-460f-866b-279b398b779d" />
<img width="276" height="76" alt="image" src="https://github.com/user-attachments/assets/fed2d878-3e64-4b47-a336-fcfedeee619d" />

## Created..
<img width="1269" height="341" alt="image" src="https://github.com/user-attachments/assets/a8ccfbc5-5d37-469c-bc97-abd28da70f81" />

## Secondly, Adding Service Gateway into the Route Table...

```
Burger menu > Networking > Virtual cloud networks > Spoke VCN > Routing > RT-spoke_vcn-manual > Route Rules
```

<img width="1285" height="556" alt="image" src="https://github.com/user-attachments/assets/c1646554-adb8-4027-b008-f22f26f08f4d" />
<img width="172" height="72" alt="image" src="https://github.com/user-attachments/assets/b0199a0d-9769-4838-b037-38176fe8ab47" />
<img width="1204" height="526" alt="image" src="https://github.com/user-attachments/assets/efadea1a-a33a-4e8c-bf31-d468b273ceb9" />
<img width="836" height="175" alt="image" src="https://github.com/user-attachments/assets/29e16442-74ea-4544-9bd8-9c52c1309684" />
<img width="1349" height="281" alt="image" src="https://github.com/user-attachments/assets/be640888-c57e-412e-b413-c71cc7797147" />
<img width="232" height="75" alt="image" src="https://github.com/user-attachments/assets/e9e083c7-82bf-4c49-875a-20e1ec38eaba" />

## Route rule Added...

<img width="1276" height="473" alt="image" src="https://github.com/user-attachments/assets/f2a84237-a1f3-49a4-8864-1e3a5b1d2e2b" />

## Now, Main thing Allowing Egress Rule in Security List...

```
Burger menu > Networking > Virtual cloud networks > Spoke VCN > Security > Security Lists > custom_sl-private-subnet_spoke-vcn > Security Rules > Egress Rules.
```
<img width="1265" height="499" alt="image" src="https://github.com/user-attachments/assets/9caacf11-e6a9-480f-8911-177126988a62" />

## Allowing 0.0.0.0/0 Destination using All protocols for Outbound Traffic..

<img width="1301" height="348" alt="image" src="https://github.com/user-attachments/assets/e971d204-8d9b-4e62-873e-92b092328d59" />

## OCI-CLI Installation & Configuration..

 **Install python3 & python3-pip if not already Installed...**

## Verification

```
python --version
```
```
python3 -m pip --version
```

## Installation
```
sudo dnf install python3-pip -y
```
<img width="655" height="270" alt="image" src="https://github.com/user-attachments/assets/a3a98a45-b3a0-47e3-9185-c79a27d5bdfc" />
<img width="945" height="451" alt="image" src="https://github.com/user-attachments/assets/b47eb348-3e17-457c-9583-ec97a1252c6b" />

## Installation..

```
python3 -m pip install oci-cli --upgrade
```
<img width="926" height="457" alt="image" src="https://github.com/user-attachments/assets/7e4e0d01-8fc7-442a-8938-3c59128c052b" />

## Verification..

```
oci --version
```
<img width="314" height="71" alt="image" src="https://github.com/user-attachments/assets/ea82a3c9-24cb-4787-b32b-84c8c6d47cfe" />

## OCI-CLI Configuration file setup...

```
oci setup config
```
<img width="893" height="599" alt="image" src="https://github.com/user-attachments/assets/d545590c-04df-4620-bbb4-58b1440755f0" />

## Setup API Key in OCI Console

```
Profile > Identity domain: Default > User management > select user (eg. abc1234@gmail.com) > API keys
```
<img width="1322" height="540" alt="image" src="https://github.com/user-attachments/assets/81306029-1bbc-4da3-b59f-2894245a1599" />

Choose Paste a public key, navigate to the terminal, copy paste the content..

```
cat /home/opc/.oci/oci_api_key_public.pem 
```
## Click ADD...

<img width="1066" height="547" alt="image" src="https://github.com/user-attachments/assets/a683a2b5-b557-4e69-8d70-8af980c551ad" />
<img width="1072" height="529" alt="image" src="https://github.com/user-attachments/assets/ec7c46bd-ff03-4752-b298-68ee6eda4414" />

## Terminating NAT Gateway...

## Deleting the NAT Gateway to validate that objects can be uploaded to the bucket using only the Service Gateway, since the reverse scenario is possible.

<img width="1308" height="415" alt="image" src="https://github.com/user-attachments/assets/e6ace88b-c766-445c-849d-ca1fbca11c69" />
<img width="1348" height="514" alt="image" src="https://github.com/user-attachments/assets/d7691979-3da3-44c7-a147-f2ee09c4367a" />

## Creating compressed and archived file to test upload

## Create Directory..

```
mkdir scripts
```
## Create Script Files..
```
touch scripts/script01.sh scripts/script02.sh
```
## Verify Creation..
```
ls -lrth scripts/
```
## Create Compressed Archive..
```
tar -cjvf scripts_20261009.tar.bz2 scripts
```
## Verify Creation..
```
ls -lrth
```
<img width="797" height="279" alt="image" src="https://github.com/user-attachments/assets/7d957d5f-c610-473c-84b2-8c0533d8e699" />

## Run OCI-CLI command to upload this archive file to OCI bucket..

```
oci os object put -bn <bucket-name> --file <archive-name>
```
<img width="814" height="309" alt="image" src="https://github.com/user-attachments/assets/4f5ba11c-f610-4a3d-9844-130d3550803c" />

## Finally Verifying Object Upload in Bucket in OCI Console..

<img width="1310" height="495" alt="image" src="https://github.com/user-attachments/assets/ff672a50-e7e8-4168-8c95-30a019c65191" />


# THANKYOU!









