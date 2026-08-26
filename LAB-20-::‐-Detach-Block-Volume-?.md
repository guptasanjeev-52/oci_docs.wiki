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

## comment out the line..
```
add # before the line
```
<img width="950" height="720" alt="image" src="https://github.com/user-attachments/assets/3eea8ccf-d029-4848-88f4-991590acf0a7" />

## Now we have to run the iSCSI Disconnect command which will show a successful message...

<img width="1265" height="90" alt="image" src="https://github.com/user-attachments/assets/24851656-9271-425a-8aea-f8a4d6295f6f" />

### Now we will verify if the volume is detached
```
lsblk
```
<img width="621" height="113" alt="image" src="https://github.com/user-attachments/assets/6794160c-3285-4098-afdb-9b0827980b4f" />

In OCI console navigate to storage details page of the instance and click the actions menu in the Attached block volumes section and click Detach volume
```
Burger menu > Compute > Instances > the instance (bastion-server1) > Storage > Actions > Detach
```

<img width="1276" height="544" alt="image" src="https://github.com/user-attachments/assets/22755f78-8c8c-4755-a26a-aa0a42d05fcd" />

<img width="1293" height="372" alt="image" src="https://github.com/user-attachments/assets/1748ccae-aa32-4962-9d54-36b34e5380df" />

<img width="646" height="364" alt="image" src="https://github.com/user-attachments/assets/dbb26ba4-f2bd-475a-a0de-013cf947b011" />

<img width="1259" height="414" alt="image" src="https://github.com/user-attachments/assets/d03dc4c7-4f96-49cc-8750-9c375f4f6049" />

<img width="1270" height="351" alt="image" src="https://github.com/user-attachments/assets/9c2d2a89-abb5-450e-9572-dce5b111ca8a" />

## Block Volume Detached Successfully...

# THANKYOU !










