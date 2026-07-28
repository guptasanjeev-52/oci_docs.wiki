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


















