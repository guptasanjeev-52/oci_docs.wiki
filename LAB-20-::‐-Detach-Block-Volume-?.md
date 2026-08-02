# Detaching Block Volume...
     Detaching a Block volume in OCI is the process of safely disconnecting a block storage volume from a compute instance,
        while keeping all the Data intact , so the volume can be attached again later or to another Instance...

## Firstly , open the block volume and then the attached instance part....go in the iSCSI command..

<img width="1060" height="544" alt="image" src="https://github.com/user-attachments/assets/71f2c1de-b298-4026-ab80-863abdb272da" />

## Now , open the putty configuration and log in to instance key and run the following command...which has been runned while attaching the block volume,
    and also Mounted Block Volumes for Immediate Use...

```
lsblk
```
<img width="552" height="154" alt="image" src="https://github.com/user-attachments/assets/1bcfe150-a499-4f7a-b256-5ca805e66161" />

```
df -h
```
<img width="651" height="176" alt="image" src="https://github.com/user-attachments/assets/f6bece46-9c24-4b64-a94a-48651a216747" />

```
sudo umount /u01
```
<img width="358" height="32" alt="image" src="https://github.com/user-attachments/assets/31000712-6646-471a-a8de-ad787d1f2ae3" />

```
lsblk
```
<img width="504" height="148" alt="image" src="https://github.com/user-attachments/assets/bd45725f-999a-41dd-bd2f-f40073e04482" />

```
df -h
```
<img width="617" height="168" alt="image" src="https://github.com/user-attachments/assets/1d2c5446-ba11-42b6-ad28-0bf7a625bcaa" />

```
sudo vi /etc/fstab
```
<img width="436" height="30" alt="image" src="https://github.com/user-attachments/assets/d6bc90ad-75bf-4fec-93b1-725f5feffa98" />













