### TYPES OF STORAGES IN SHORT BRIEF...
      There are THREE Types of Storages in OCI...
       1.) BOOT VOLUME.
       2.) BLOCK VOLUME.
       3.) OBJECT / ARCHIEVE STORAGE..

 Firstly , there are TWO types of DATA... (STRUCTURED & UNSTRUCTURED)

1.) STRUCTURED DATA ::- In structured data the data is **always** in the format of **FILES & FOLDERS** and It is **always stored** in **Block volume (ROM of VIRTUAL COMPUTER).**
    
2.) UNSTRUCTURED DATA ::- In unstructured data the data is in the form of **NO-FORMAT** MODE.(** Images , PDF , ZIP FILES , files & Folders** as well.)

***

# OBJECT STORAGE/ ARCHIEVE STORAGE..
     **OBJECT STORAGE is a cloud Storage service that stores Unstructured Data as Object inside Buckets. **
     **It is highly Scalable , Durable and main thing very low cost service , all kind of Ideal Backups , archives , media , files & Documents are Stored.**
      
### Follow Step-by-Step: Create Bucket

## Step 1: Login to OCI Console...
```
Burger menu > Storage > Object Storage & Archive Storage > Buckets
```

<img width="1318" height="299" alt="image" src="https://github.com/user-attachments/assets/ab24e726-9fa0-484f-bbc6-97f5574d4bc5" />

**Click Create bucket**

<img width="450" height="318" alt="image" src="https://github.com/user-attachments/assets/6f610e88-d36e-4148-b076-823d7f56cc0c" />

**Give the NAME & Following Details.**

<img width="837" height="384" alt="image" src="https://github.com/user-attachments/assets/b71d6812-6f74-425b-a564-529ffa6fcbb8" />

**Namespace**::- Default value is NAMESPACE. Bucket scope as NAMESPACE means that the bucket is unique only in the owning namespace/tenancy. Other tenancies can have a bucket with same name in their namespace. To find your namespace navigate to tenancy details and find Object storage namespace.

**Region**::- Bucket scope as REGION means that the bucket is regionally unique. No other tenancy can have a bucket with same name and scope REGION.


<img width="824" height="296" alt="image" src="https://github.com/user-attachments/assets/2305f2c4-9701-43b2-b4df-73e63db6d138" />

**Standard**::- The Standard storage tier is "hot" storage used for data that you need to access quickly, immediately, and frequently.

**Archive**::- The Archive Storage tier is "cold" storage used for rarely access, but that must be retained and preserved for long periods of time.

<img width="820" height="147" alt="image" src="https://github.com/user-attachments/assets/7a5130a3-528f-4219-851b-a2fa5b6a13a6" />

OR

<img width="875" height="178" alt="image" src="https://github.com/user-attachments/assets/5908676f-201f-4896-bad3-f6d348b21b2b" />

<img width="750" height="275" alt="image" src="https://github.com/user-attachments/assets/75b8bb09-d9e8-4295-8a68-52cc51e8c92b" />

**Object versioning** ::- if we Enable it then when we are saving the files in which one is already exists both Modified and Unmodified new/old Data will remain safe...(It will not overwrite.)

**Emit object events (IMP)** ::- Whenever anyone {upload / Edit / Delete} it will give Notification anything happens to Data.

**Uncommitted multipart uploads cleanup** ::- If you are uploading a large Data file and it is not uploaded in one GO then it will help and will upload in parts in chunks form. Main thing it will not lose / encrypt the Data.

**By default we go with It.**

<img width="940" height="156" alt="image" src="https://github.com/user-attachments/assets/22b1644b-988f-4f06-a1c7-d6e9c823f317" />

Click Create bucket.

<img width="294" height="80" alt="image" src="https://github.com/user-attachments/assets/04773955-40eb-4424-86eb-b207f7a20f10" />

**Hence Bucket is successfully created..**

<img width="1135" height="209" alt="image" src="https://github.com/user-attachments/assets/eebe9d26-3f01-4bbd-abf9-b922b5676aa7" />

***

## Step 2 : Upload Object (File).

```
Bucket details (medical_bucket) >>> Objects
```
**Click Upload objects**

<img width="737" height="448" alt="image" src="https://github.com/user-attachments/assets/8a95061a-b1d1-4ea9-b3e5-cb73e4adf8c7" />

<img width="927" height="451" alt="image" src="https://github.com/user-attachments/assets/134d320f-5f8a-4b00-8689-daa3b7101388" />
<img width="850" height="92" alt="image" src="https://github.com/user-attachments/assets/2f181a79-cf05-4a9c-98cd-19c35eb274a2" />

**File uploaded Successfully...**

<img width="986" height="257" alt="image" src="https://github.com/user-attachments/assets/7c9d7637-9dd0-4948-a45e-56d26990d380" />

**Click on the NEXT and On Review Option Check and click on the Upload Object**

<img width="1328" height="499" alt="image" src="https://github.com/user-attachments/assets/e4d5b927-b547-4aa4-99c0-a6b1271dc37f" />

**Click on the Upload Object **

Hence , Uploading file in the object storage successfully Done..

<img width="1313" height="442" alt="image" src="https://github.com/user-attachments/assets/0ff36d06-490c-4d1b-9a26-f5797f9885b9" />

<img width="1285" height="439" alt="image" src="https://github.com/user-attachments/assets/acd8b9ad-3a74-4d3c-855b-43bc4d6dd313" />

***
## Step 3::- Creating Pre-Authenticated Request (PAR).

**A PAR allows users to access or upload objects without having OCI credentials. It is a time-limited, secure URL. Used to share private objects securely without login.**

```
open Buckets >> Management >> Go to Pre-Authenticated Requests >> Click Create Pre-Authenticated Request.
```
<img width="1356" height="257" alt="image" src="https://github.com/user-attachments/assets/85ab90ed-d4ef-440f-8095-a75457d16a1c" />

<img width="1067" height="216" alt="image" src="https://github.com/user-attachments/assets/f90e6060-f162-40a7-aaad-0b3a85ab20f4" />

Fill up The Name...

<img width="1079" height="156" alt="image" src="https://github.com/user-attachments/assets/4a5a9e73-0a20-4d23-b312-8718c3a73d33" />

• Pre-authenticated request target:

**Bucket (all objects)**::- This option creates a request that grants access to every object currently stored within the entire bucket

**Object (specific file)**::- This option creates a request that applies strictly to one specific individual file or object.

**Objects with prefix**::- This option creates a request that applies to all objects whose names begin with a specific string or folder path.

• Access type:

**Permit object reads**::- This allows the user to view or download objects, but they cannot upload new files or modify existing ones.

**Permit object writes**::- This allows the user to upload new objects to the bucket, but they cannot see or download what is already there.

**Permit object reads and writes**::- This provides full access to both download existing data and upload new data using the same request URL.

• Expiration Date is compulsory to set..

<img width="1282" height="459" alt="image" src="https://github.com/user-attachments/assets/18e8e2b0-95eb-43cb-bb49-e830a862c51f" />

<img width="861" height="82" alt="image" src="https://github.com/user-attachments/assets/c8270906-912e-47f9-a27a-903a5dec0448" />

**Click Create pre-authenticated request**

<img width="375" height="72" alt="image" src="https://github.com/user-attachments/assets/161143e2-8554-4c39-a4fe-29febe2a1970" />

**Pre-authenticated request details page will now show up from there copy Pre-authenticated request URL for your records. It will not be shown again and click Close**

<img width="1086" height="554" alt="image" src="https://github.com/user-attachments/assets/6da596c3-dca0-4dd2-a2da-8f089e395b39" />

**Now you can paste that URL in browser and it will open that object**

<img width="972" height="620" alt="image" src="https://github.com/user-attachments/assets/5568f7bf-9e25-4eeb-aaed-e2d78e6bf27f" />

***

## Step 4 ::- Creating Lifecycle Policy Rules..

**Lifecycle management helps you reduce costs by automating the movement or deletion of data. Automate storage cost management.**

```
Open Bucket >> Go to policies >> Go to Lifecycle Policy Rules >> Click Create Rule.
```
<img width="1331" height="309" alt="image" src="https://github.com/user-attachments/assets/fc551b37-94da-4e96-97ff-88f782d4f74f" />

<img width="1051" height="183" alt="image" src="https://github.com/user-attachments/assets/808ff76e-63ab-4d5a-bfec-a1716a2fd4f4" />

<img width="909" height="383" alt="image" src="https://github.com/user-attachments/assets/e24046ef-05f4-4918-8750-1bc898e7c0c9" />

**FIXING ERROR**
```
Allow service objectstorage-us-ashburn-1 to manage object-family in tenancy
```
<img width="1014" height="486" alt="image" src="https://github.com/user-attachments/assets/093c0b90-2659-4c1d-a2f0-81dc1209c1df" />

<img width="860" height="170" alt="image" src="https://github.com/user-attachments/assets/08d1be81-1d95-4fd2-b945-b0ba01f823eb" />

**Fill up the Details & parameters.**

<img width="1053" height="160" alt="image" src="https://github.com/user-attachments/assets/81889bc8-7ee1-4a70-b8a9-3098574f3054" />

** Target:**

**Objects** ::- This targets the actual files stored in your bucket, allowing you to automatically transition them to different storage tiers or delete them after a set time.

**Uncommitted multipart uploads** ::- This targets failed or incomplete file uploads that are taking up space; the rule can automatically clean these up to prevent unnecessary storage costs.

• Lifecycle Action::- Move to Archive

<img width="1211" height="366" alt="image" src="https://github.com/user-attachments/assets/e701bbed-1828-4a25-8b87-d0e45ea51bc4" />

**Lifecycle policy rules created Successfully...**

<img width="1080" height="381" alt="image" src="https://github.com/user-attachments/assets/9aa5629c-857d-4a28-a25e-c9a8e79c8347" />

***

## Step 5::- Creating Retention Rule..

**Retention rules are for Compliance and Security. They prevent objects from being deleted or modified, even by an administrator. Protect objects from deletion/modification (compliance/legal use)**

```
Open Bucket >>> Go to Policies >>> Go to Retention Rules >>> Click Create Retention Rule..
```
<img width="1357" height="183" alt="image" src="https://github.com/user-attachments/assets/44735afb-cb2c-415f-b1ac-9c4f66dbff82" />

<img width="1056" height="179" alt="image" src="https://github.com/user-attachments/assets/7f75ce01-8619-4fce-a815-c01335b6b5a8" />

**Fill up the Details & parameters.**

<img width="880" height="162" alt="image" src="https://github.com/user-attachments/assets/ee49c85a-0001-4a63-acbb-7f1087242a34" />

**Select Retention Rule Type..**

<img width="1287" height="174" alt="image" src="https://github.com/user-attachments/assets/346bc6c1-e972-4d05-98df-8353d7607a1e" />

**Time-bound**::- Object modification is prevented for the retention duration you specify.

**Indefinite**::- Object modification is prevented until you delete the retention rule.

**The retention duration that you specify is applied to each object individually, and is based on the object's last modified timestamp.**

<img width="1059" height="178" alt="image" src="https://github.com/user-attachments/assets/e785bb0a-be36-4d7c-8f63-eb634c88d7ea" />

<img width="925" height="149" alt="image" src="https://github.com/user-attachments/assets/60bb1896-5ff1-48e4-a8e8-48295aa814f2" />

**Click on CREATE..**

<img width="213" height="82" alt="image" src="https://github.com/user-attachments/assets/ddafd7fe-888a-4070-a528-8eb5c33b6eee" />

**Hence Created...**

<img width="1053" height="117" alt="image" src="https://github.com/user-attachments/assets/68c7c6a9-a131-49a1-956a-88b26069edaf" />

**Optional**::- Lock the Rule

After testing, you can click Lock then you Cannot delete objects before expiry & also Cannot modify rule.
Once locked, rule cannot be removed or changed.

# THANKYOU!














