# BLOCK VOLUME...
### Block volume is a virtual hard disk (Storage) that you can attach to a compute instance (virtual machine) to store your Data.
Just like we connect an EXTERNAL HARD DRIVE to the computer to STORE FILES, in OCI you can attach a BLOCK VOLUME to a COMPUTE INSTANCE to store data, applications, databases and Backups (ROM OF THE COMPUTER).

1.) It stores files and Data.

2.) It can be ATTACHED or DETACHED from a compute instance.

3.) Data remains safe even if the compute instance is stopped or Restarted.

4.) You can increase its size whenever needed.

5.) One Instance can use Many Block Volumes but one block volume cannot be used for many block volumes.

## CREATING BLOCK VOLUME...

# Firstly log in to the OCI and Click on The Burger Menu...
```
STORAGE >>>  BLOCK VOLUMES.
```
<img width="626" height="522" alt="image" src="https://github.com/user-attachments/assets/39ba0ca1-7ffb-478d-be3f-d2fd5d4681a8" />

1.) On the Block volumes page click Create block volume...

<img width="872" height="268" alt="image" src="https://github.com/user-attachments/assets/a04a1c44-c9b9-4abf-9ea0-2c8115a49509" />

2.) Page is opened Give a Name and Select the compartment...

<img width="907" height="464" alt="image" src="https://github.com/user-attachments/assets/3ffa52d3-7112-4d24-8980-3e74c37e54d6" />

3.) From the Availability domain dropdown select the same AD in which your compute instance resides...

<img width="866" height="194" alt="image" src="https://github.com/user-attachments/assets/bd244b6f-4090-42df-9e32-5edf46230111" />

4.) In the Volume size and performance section there are two options Default and Custom to customize the block volume select Custom which takes two inputs Volume size (in GB) and VPUs type.

**Default**..

<img width="512" height="391" alt="image" src="https://github.com/user-attachments/assets/847a6931-a48f-4a6d-9076-8a15f9cf67f7" />

**Custom**..

Volume size (in GB): ranges from 50 GB to 32 TB and volume performance varies with volume size

<img width="927" height="235" alt="image" src="https://github.com/user-attachments/assets/30eee05f-d1e8-41ce-b5cd-9b276515c6a3" />

6.) Target volume performance: Represented in VPU (Volume Performance Unit) select a preferred option from the VPUs type dropdown or enable Performance based auto-tune which dynamically adjust the volume performance between VPUs specified for default and maximum.

<img width="838" height="400" alt="image" src="https://github.com/user-attachments/assets/913761e3-99f2-4e12-85e4-c05dc4e74f18" />

<img width="956" height="329" alt="image" src="https://github.com/user-attachments/assets/54defbf7-e2e6-416d-99c7-c9355da351cc" />

7.) Choose backup policy...

<img width="925" height="130" alt="image" src="https://github.com/user-attachments/assets/781c966b-6e10-41e5-ba66-d0eebd301ba7" />

**GOLD POLICY** ::- HIGHLY CHOOSED/APPLICABLE.

<img width="1333" height="280" alt="image" src="https://github.com/user-attachments/assets/7f8c0fc1-2c7f-4334-bcad-14239005272a" />

**SILVER POLICY** ::-

<img width="1293" height="288" alt="image" src="https://github.com/user-attachments/assets/997684bf-61af-4bee-8234-e116ba18df45" />

**BRONZE POLICY** ::-

<img width="1261" height="264" alt="image" src="https://github.com/user-attachments/assets/a0229268-4b83-4ce3-b8a5-6c3a5e8f041a" />

8.) In the Cross ad/region replication section you can enable it and you can select region, AD, type Volume replica name, and select encryption from the sub section Cross region replica encryption but to access this replica you must have an instance in same region/AD. Instead of relying on tradition backups you can create up-to-date standby replicas for disaster recovery, geographical migrations, or business expansion but only if you are subscribed to multi-region then only you can replicate over other region.

<img width="957" height="370" alt="image" src="https://github.com/user-attachments/assets/585852fe-117c-4029-bec3-e9f62eb6256e" />

<img width="1346" height="233" alt="image" src="https://github.com/user-attachments/assets/ab7e2a17-4f91-4127-8e61-cd4eb1342e66" />

<img width="1317" height="243" alt="image" src="https://github.com/user-attachments/assets/adef3c7c-1172-46c8-a4b2-a5e430bd4afc" />

9.) Finally click on Create block volume...

<img width="477" height="118" alt="image" src="https://github.com/user-attachments/assets/9ee356b0-aa54-48d9-9cd7-6ace1afacd37" />

**CREATED SUCCESSFULLY**...

<img width="1291" height="210" alt="image" src="https://github.com/user-attachments/assets/3e87d2c3-9342-4b19-83dd-2c3c2855635e" />

***
## Attach Block Volume to an Instance in OCI...
```
BURGER MENU >>> STORAGE >>>  BLOCK VOLUMES
```
1.) Select the Right Compartment in which you have Created the Block Volume...

<img width="750" height="332" alt="image" src="https://github.com/user-attachments/assets/0e56e04f-b1ac-41ed-ba5c-ac0c54b24da7" />

2.) Click on the block volume Name...

<img width="147" height="87" alt="image" src="https://github.com/user-attachments/assets/6f3eb502-f094-44a1-9149-15e29b7c7b16" />

<img width="1331" height="525" alt="image" src="https://github.com/user-attachments/assets/b43552dc-e35e-48a3-9faa-6fca399ea41b" />

3.) Click on the ATTACHED INSTSANCES..

<img width="171" height="65" alt="image" src="https://github.com/user-attachments/assets/f06e0c00-4fc8-492f-aba5-29fd63addf70" />

4.) Selecting the Attachment type...

<img width="1099" height="261" alt="image" src="https://github.com/user-attachments/assets/da6c3761-8ef4-4a74-806d-3b043a5f3553" />

5.) Selecting the Access type...

<img width="1064" height="327" alt="image" src="https://github.com/user-attachments/assets/c9cf4d7d-5389-41e7-b616-d22471c54501" />

6.) Select the INSTANCE..

<img width="1075" height="514" alt="image" src="https://github.com/user-attachments/assets/5f1bbc67-f143-45c7-82bd-73dd283b71c6" />

7.) Click Attach and it will ask you to run the block volume's ISCSI Command...

<img width="233" height="99" alt="image" src="https://github.com/user-attachments/assets/5bdd8ec2-2fb4-40aa-b297-d942d51dc1c4" />

<img width="643" height="375" alt="image" src="https://github.com/user-attachments/assets/8e14abeb-d4fb-4368-9d3c-45d368dc3b73" />

***
## Attach Block Volume to an Instance via PuTTY

<img width="637" height="319" alt="image" src="https://github.com/user-attachments/assets/07900e2d-4e5c-483d-a111-1ffb317ee3e2" />

1.) Firstly , Open the PuTTY CONFIGURATION and check existing volumes in the server using lsblk (list block devices) this displays detailed information about all available storage devices...
```
lsblk
```
<img width="536" height="222" alt="image" src="https://github.com/user-attachments/assets/2f04622f-898c-4852-8750-170696ca84c1" />

**sda is a disk inside which there are three partitions sda1, sda2, and sda3**

2.) To attach or detach run iSCSI commands in PuTTY terminal and to view iSCSI commands locate the instance in the list of Attached instances for a volume and click on three dots actions menu in the right and click on iSCSI IPv4 commands & information...

<img width="1265" height="380" alt="image" src="https://github.com/user-attachments/assets/8607c922-2d0c-40e3-9d3c-975825a989bc" />

<img width="1280" height="283" alt="image" src="https://github.com/user-attachments/assets/9b543e4c-5e52-47fe-9b14-57e3b2c9cc25" />

<img width="1075" height="464" alt="image" src="https://github.com/user-attachments/assets/35492c0e-578f-4a81-94b7-fa4667b348d4" />

3.) To Attach a new block volume to an instance copy iSCSI attach command and paste into terminal....

<img width="669" height="142" alt="image" src="https://github.com/user-attachments/assets/bd9b185f-19ea-471b-9ef9-6916d74a325d" />

4.) Verify attachment using lsblk command and also run df -h to check if it's mounted and you will see it's not mounted..

<img width="528" height="128" alt="image" src="https://github.com/user-attachments/assets/cac6a62b-f9fc-4d38-8b1e-f22e6e0a147a" />

<img width="630" height="159" alt="image" src="https://github.com/user-attachments/assets/58ccedd6-469d-4345-b436-63e9ada581d0" />

***
## Mounting Block Volumes for Immediate Use...

            +---------------------------+
            |     Raw Block Device      |
            |   (/dev/sdb, /dev/nvme1)  |
            +-------------+-------------+
                          |
                          v
            +---------------------------+
            |     PV – Physical Volume  |
            |  (LVM metadata + PEs)     |
            +-------------+-------------+
                          |
                          v
            +---------------------------+
            |     VG – Volume Group     |
            |  (Storage pool of PVs)    |
            +-------------+-------------+
                          |
                          v
            +---------------------------+
            |     LV – Logical Volume   |
            | (Flexible virtual disk)   |
            +-------------+-------------+
                          |
                          v
            +---------------------------+
            |   Filesystem (ext4/xfs)   |
            | (Organizes files/dirs)    |
            +-------------+-------------+
                          |
                          v
            +---------------------------+
            |        Mount Point        |
            |   (/data, /mnt/backup)    |
            +---------------------------+

1.) Create a new partition

**Format the disk with fdisk /dev/sdb command, and type m for help**
```
sudo -i
fdisk /dev/sdb
```
<img width="600" height="130" alt="image" src="https://github.com/user-attachments/assets/f9a481ef-cbc1-4a4d-bccc-e1926e62392c" />

<img width="479" height="24" alt="image" src="https://github.com/user-attachments/assets/2c3b28a8-1816-437e-80bf-2e75e87c8695" />

<img width="518" height="460" alt="image" src="https://github.com/user-attachments/assets/50e45420-96ab-459e-8021-e0c517b77d4c" />

*) Type n to create new partition then it will ask few values leave all to default and just click enter finaly you will see a message Created a new partition ... then type w and click enter...

<img width="619" height="235" alt="image" src="https://github.com/user-attachments/assets/989630e6-f35c-4543-90e8-3f725271de24" />

2.) Create a Physical Volume (PV)

  ** Create PV using pvcreate /dev/sdb1**
```
pvcreate /dev/sdb1
```
<img width="538" height="52" alt="image" src="https://github.com/user-attachments/assets/63d07a42-b488-44b0-b331-b0071c6f7f31" />

**Verify using pvdisplay /dev/sdb1**
```
pvdisplay /dev/sdb1
```
<img width="525" height="152" alt="image" src="https://github.com/user-attachments/assets/549ee1d4-e8cc-41ca-94ae-5c10ee816c2f" />

3.) Create a Volume Group (VG)

 ** Create VG using vgcreate vg_u01 /dev/sdb1**
```
vgcreate vg_u01 /dev/sdb1
```
<img width="513" height="41" alt="image" src="https://github.com/user-attachments/assets/61643b6a-b4ea-4ab9-8ced-c64b0909a724" />

**Verify VG creation using vgdisplay vg_u01 which also display number of Physical Extent (PE)**
```
vgdisplay vg_u01
```
<img width="584" height="253" alt="image" src="https://github.com/user-attachments/assets/8322675f-10bd-4c72-8fa4-828a077e1790" />

4.) Create a **Logical Volume (LV)** and map it to our **Volume Group (VG)**
```
lvcreate -l 12799 -n lv_u01 vg_u01
```

  ** -l 12799: Specifies the size of the logical volume in Logical Extents (LE)**
   **-n lv_u01: The name flag**

<img width="560" height="28" alt="image" src="https://github.com/user-attachments/assets/db03a8ba-454b-49fb-83f0-5bd5c74319b0" />

Here the number 12799 represent the number of Physical Extent (PE) in vg_u01. Each extent is typically 4MB, so this coluld create a LV of approximately 49.99GB (12799 extents * 4MB per extent).
To check the size of created LV run lsblk

<img width="565" height="148" alt="image" src="https://github.com/user-attachments/assets/ccb1a75a-9437-4dfa-acee-5fbc67e64046" />

```
ls -l /dev/mapper/vg_u01-lv_u01
```
<img width="606" height="38" alt="image" src="https://github.com/user-attachments/assets/cf3147f6-cb13-40cd-8256-8c5cc542dfd2" />

**Logical volume is created inside our volume group.**

5.) Format this LV using a file system...

```
mkfs.ext4 /dev/mapper/vg_u01-lv_u01
```
<img width="626" height="174" alt="image" src="https://github.com/user-attachments/assets/f6867ffa-9f6e-4a1c-8d6a-4f0cee0ba820" />

6.) Create a directory and mount the ext4 file system LV...

```
mkdir /u01
lsblk
```
<img width="616" height="160" alt="image" src="https://github.com/user-attachments/assets/39b4addf-c786-44c5-b5d8-ac9d9bc1f57a" />

```
mount -t ext4 /dev/mapper/vg_u01-lv_u01 /u01
df -h
```
<img width="622" height="190" alt="image" src="https://github.com/user-attachments/assets/91c00d47-bedc-4869-908e-79a7a9dd9c07" />

Now , we can see the LV is mounted at newly created mount point /u01...

***

## Mounting Block Volumes Permanently...

**It is important to permanently mount a volume in /etc/fstab or else after server reebot the temporarily mounted volume will be unmounted**

```
vi /etc/fstab
```
<img width="870" height="390" alt="image" src="https://github.com/user-attachments/assets/33fbfac4-9c14-4bea-9fa0-0c17ef4d7629" />

**Here add /dev/mapper/vg_u01-lv_u01 /u01 ext4 defaults,_netdev,nofail 0 2 after the last line of fstab file and to write & quit type :wq**

```
/dev/mapper/vg_u01-lv_u01 /u01 ext4 defaults,_netdev,nofail 0 2
```

```
:wq
```
<img width="878" height="669" alt="image" src="https://github.com/user-attachments/assets/89e89f70-894f-43da-af2f-dbc88c9516b1" />

Use mount -a command (or mount --all) to mount all filesystems defined in the system's filesystem table (/etc/fstab) that are not already mounted. To verify reboot the server and use df -h command and see if the BV is automatically mounted or not.

<img width="624" height="193" alt="image" src="https://github.com/user-attachments/assets/28e3e623-b427-4899-8ea9-7aeb6faeb4fc" />

# THANKYOU!










