# Converting files in ZIP File...   

Oracle cloud Infrastructure (OCI) allows us to upload files to an **OBJECT STORAGE BUCKET** Using either the **OCI console** or the** Command line Interface (CLI)** 
    When transferring files from a Linux compute Instance , it is usually better to compress them before uploading. compression reduces the file size , which helps save object storage space and lowers storage costs. Although compression takes some CPU time , it is beneficial for long term Storage.

**Archive vs Compression**

People often think archiving and compression are the same, but they perform different tasks.
tar (Tape Archive)
The tar command combines multiple files and folders into a single archive file...

Important points::-
1.) It does not reduce the file size.
2.) It keeps the original folder structure.
3.) It preserves file permissions and metadata.
4.) It is mainly used to package multiple files together.

gzip and bzip2
Unlike tar, gzip and bzip2 are compression tools.

Their purpose is to::-

1.) Reduce file size.
2.) Compress one archive or file.
3.) Save storage space.
4.) They do not create archives by themselves, so they are commonly used together with tar.

How tar Works
Creating a normal archive::-
```
tar -cvf backup.tar source_folder
```

This command only creates a single archive file.
If compression is required, tar can send the archive to a compression program.
For example::-
-z → use gzip
-j → use bzip2

## Compression Methods

**Using gzip (-z)**

gzip is a fast compression method.

Advantages:
Compresses files quickly // Uses less CPU  // Best for daily backups // Produces slightly larger compressed files compared to bzip2.

Common extensions::-
```
.tar.gz
.tgz
```
**Create a gzip archive.**
```
tar -czvf destination-file_20260725.tar.gz source
```

**Extract a gzip archive**
```
tar -xzvf source-file_20260725.tar.gz
```

**Using bzip2 (-j)**

bzip2 focuses on achieving better compression.
Advantages::-

Creates smaller files // Saves more storage space // Ideal for long-term storage.

Disadvantages::-

Compression is slower // Uses more CPU resources.

 Common extensions::-
```
.tar.bz2
.tbz2
```

**Create a bzip2 archive**
```
tar -cjvf destination-file_20260725.tar.bz2 source
```

**Extract a bzip2 archive**
```
tar -xjvf source-file_20260725.tar.bz2
```

TAR Command Flags // Summary.

-c = Create a new archive
-x = Extract an archive
-z = Compress or extract using gzip
-j = Compress or extract using bzip2
-v = Display progress (Verbose mode)
-f = Specify the archive file name

Summary
tar ::- Combines multiple files into one archive.
gzip ::- Fast compression with lower CPU usage.
bzip2 ::- Better compression ratio but slower processing.
tar + gzip ::- Good for regular backups.
tar + bzip2 ::-  Better choice for long-term storage where saving space is important.

***

<img width="508" height="427" alt="image" src="https://github.com/user-attachments/assets/a9936e95-28ba-400a-8479-bb48a7d39ad2" />

<img width="532" height="403" alt="image" src="https://github.com/user-attachments/assets/7a38db54-7aed-4759-9cca-6e9ffddb08bd" />

**Run this command to send file to bucket**

```
oci os object put -bn medical-bucket --file scripts31072026.tar
```
<img width="746" height="72" alt="image" src="https://github.com/user-attachments/assets/82675eb6-1645-4e56-9214-0dd2a20cdc71" />

***
## Download OCI cli package

Run below command to download OCI cli package

a)install Python 3 if not already installed:

```
sudo dnf install python3
```

write y to begin the installation

<img width="648" height="508" alt="image" src="https://github.com/user-attachments/assets/4f505786-cadc-4b06-97fc-36e93624944f" />
<img width="589" height="88" alt="image" src="https://github.com/user-attachments/assets/779e48d0-0246-4693-bb92-6d4ce6cf2a86" />

b)Install pip (Python package installer):

```
sudo dnf install python3-pip
```
write y to begin the installation

<img width="645" height="425" alt="image" src="https://github.com/user-attachments/assets/3715d65e-d2fc-45b6-ad95-5d431ef0f725" />

c)Install OCI CLI using pip:

```
python3 -m pip install oci-cli --upgrade
```

<img width="628" height="698" alt="image" src="https://github.com/user-attachments/assets/60c29edb-f4b4-43a9-8092-734f504d39a5" />
<img width="596" height="403" alt="image" src="https://github.com/user-attachments/assets/9fdeb722-461b-4253-b8ac-fa6dd5d125c9" />
<img width="593" height="595" alt="image" src="https://github.com/user-attachments/assets/44ca90c5-1f87-47fd-be79-7c397b7406b8" />

The OCI cli package has been successfully downloaded.

d)Verify the installation:

```
oci --version
```
<img width="312" height="46" alt="image" src="https://github.com/user-attachments/assets/182daa46-2a4b-4471-b323-80f2e9885e73" />

Again Run below command to send file in bucket

```
oci os object put -bn Test-bucket --file scripts01012025.tar
```
<img width="737" height="294" alt="image" src="https://github.com/user-attachments/assets/91d4e0b4-3c35-4ac0-9141-e5fcba5c77cf" />

Say no to creating through browser.

We will create through CLI.

Always enter default location to save config file

Enter user's OCID




<img width="646" height="709" alt="image" src="https://github.com/user-attachments/assets/35de31e1-223f-4ad0-a697-c2a54e1b872f" />
<img width="810" height="204" alt="image" src="https://github.com/user-attachments/assets/17820fc8-e30e-4698-8c34-4f17ae9dd94d" />
<img width="815" height="508" alt="image" src="https://github.com/user-attachments/assets/f4116913-f260-4f38-8726-be1e1269dc5f" />
<img width="774" height="563" alt="image" src="https://github.com/user-attachments/assets/706889a0-ee3c-471e-9287-485b767fa126" />
<img width="446" height="55" alt="image" src="https://github.com/user-attachments/assets/1ce5d4f3-7446-41f3-b340-c8e03f582151" />
<img width="767" height="324" alt="image" src="https://github.com/user-attachments/assets/12d6ceb0-1a9f-4ec2-9448-8754c9095525" />
<img width="1289" height="718" alt="image" src="https://github.com/user-attachments/assets/ad506e01-b508-4aff-85d7-534d54ba0ae4" />
<img width="820" height="606" alt="image" src="https://github.com/user-attachments/assets/31cad79f-d5b1-47f5-96bb-6eed3ec4043b" />
<img width="967" height="51" alt="image" src="https://github.com/user-attachments/assets/b2073797-cea1-4de4-8f8e-d6cfd0cc80a9" />

<img width="1363" height="581" alt="image" src="https://github.com/user-attachments/assets/58d5290b-545e-48da-957c-94c6b2cd2673" />

<img width="1344" height="571" alt="image" src="https://github.com/user-attachments/assets/0d1b3b93-7951-4588-9fa4-6e28f215107c" />

