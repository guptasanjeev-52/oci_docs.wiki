# Steps to Resize Block Volumes...

## Firstly , Open the OCI Console and Click on Burger Menu...
```
Burger Menu >>> Block Volumes 
```
<img width="905" height="514" alt="image" src="https://github.com/user-attachments/assets/41876a18-4956-4220-8029-92c71c52a90d" />

### In The Block Volumes click on the three Dots in the last and Select the EDIT option...

<img width="1341" height="558" alt="image" src="https://github.com/user-attachments/assets/fd64736c-32ac-4039-a638-968d286f74ee" />

### Click on the upside arrow on the Block volume size upgrade it how much you want to increase the SIZE...we are Increasing by 10GB and Update IT.

<img width="1070" height="525" alt="image" src="https://github.com/user-attachments/assets/22d27236-2cd2-4b40-9a28-1cc97e473542" />

<img width="984" height="295" alt="image" src="https://github.com/user-attachments/assets/c1167fa1-fc87-4ed8-8b3a-2fdcb37831c4" />

<img width="461" height="177" alt="image" src="https://github.com/user-attachments/assets/f9374833-067d-4db3-8346-e8766628b38f" />

<img width="213" height="73" alt="image" src="https://github.com/user-attachments/assets/91cf8b26-33bd-4b5b-9203-b6ca2039b776" />

<img width="591" height="207" alt="image" src="https://github.com/user-attachments/assets/dc208d77-ffae-4975-80bd-b9c7ea3f5292" />

## Increase in Disk Size

**Next, we will receive a rescan commands that needs to be run in PuTTY to increase the size of the block volume.**

<img width="608" height="368" alt="image" src="https://github.com/user-attachments/assets/0bb7f4ed-4606-4578-ad1b-94fe24012afb" />

```
sudo -i
```
```
lsblk
```
<img width="510" height="146" alt="image" src="https://github.com/user-attachments/assets/f5ab71c1-9376-447d-ac26-99e269eba011" />

### RUN the COMMAND in the putty Configuration (current size of the specific disk)...
```
lsblk -ap /dev/sdb | head -2
```
<img width="558" height="54" alt="image" src="https://github.com/user-attachments/assets/69e90b4f-1afb-4af5-bcbe-404d9c747d3a" />

```
sudo dd iflag=direct if=/dev/oracleoci/oraclevd<paste device suffix here> of=/dev/null count=1
echo "1" | sudo tee /sys/class/block/`readlink /dev/oracleoci/oraclevd<paste device suffix here> | cut -d'/' -f 2`/device/rescan

```
## Now, EDIT the copied rescan command according to the current requirement (i.e., which disk we want to upgrade)

```
sudo dd iflag=direct if=/dev/sdb of=/dev/null count=1
```
<img width="602" height="70" alt="image" src="https://github.com/user-attachments/assets/2cc3ea15-481d-4e7d-8564-511242beffbc" />

```
echo "1" | sudo tee /sys/class/block/sdb/device/rescan
```
<img width="602" height="54" alt="image" src="https://github.com/user-attachments/assets/5f6c0bcf-76cf-41fc-9342-da4154ba742c" />

### Then run lsblk command to check disk size is increased or not

```
lsblk
```
<img width="597" height="153" alt="image" src="https://github.com/user-attachments/assets/41a00b36-d125-49a2-8a85-9fa812718fb6" />

```
lsblk -ap /dev/sdb | head -2
```
### Here we can see disk size is increased...

<img width="602" height="56" alt="image" src="https://github.com/user-attachments/assets/ddafeaa1-6f8a-4190-8def-5b81316dfc63" />

### But logical volume is still not increased...

```
df -h
```
<img width="595" height="179" alt="image" src="https://github.com/user-attachments/assets/6efe10a6-7281-490f-82b0-0784a7af05b4" />

## Verify whether the partition exists...
```
sudo parted /dev/sdb print
```
**In the screen below, we can see that the size of the partition remains the same as before.**

<img width="553" height="137" alt="image" src="https://github.com/user-attachments/assets/b89eb97f-5db8-4006-8fcf-073e52d83ba4" />

## Increase the partition to new size...

**Now grow the partition**

```
sudo growpart /dev/sdb 1
```

**Below we can see old and new size of partition**

<img width="604" height="63" alt="image" src="https://github.com/user-attachments/assets/3d06ec40-acd9-4398-93fb-3596c026cdb8" />

**Again run the partition command and check the size of part**

```
sudo parted /dev/sdb print
```

**Now size of the partition is increased**

<img width="542" height="130" alt="image" src="https://github.com/user-attachments/assets/ec5dc923-3a1b-4805-a0bb-3c5fce39305f" />

Run lsblk command and check size of disk and partition.

```
lsblk
```
**As we can see, the size has increased**

<img width="596" height="152" alt="image" src="https://github.com/user-attachments/assets/5c6887d7-0a9d-4966-8e03-c7884bb3ece8" />

**Now, run the command to display detailed information about a specific logical volume (lv_u01) in a volume group (vg_u01)**

```
lvdisplay -am /dev/mapper/vg_u01-lv_u01
```

**The logical volume is still the same as before; it has not increased yet**

<img width="580" height="298" alt="image" src="https://github.com/user-attachments/assets/ccc7b6c4-8b75-4b60-b010-4f555fcd7744" />

**Next, we will Resize the Physical Volume**
```
pvresize /dev/sdb1
```
```
pvdisplay /dev/sdb1
```

**Physical volume still display the old volume in allocated PE**

<img width="602" height="235" alt="image" src="https://github.com/user-attachments/assets/aaa91af9-576b-46c5-95c4-119e424d1c56" />

**we can check volume group allocated PE also**
```
vgdisplay vg_u01
```

**IN below screen, we can see total PE,allocated PE and free PE**

<img width="600" height="283" alt="image" src="https://github.com/user-attachments/assets/14df7db6-64cc-437f-810b-9c3192c7f591" />

**As we can see below, Logical volume is still not increased**

```
df -h
```
<img width="602" height="181" alt="image" src="https://github.com/user-attachments/assets/2d2bfbd8-9439-4200-bcaf-f9a786efaf68" />

```
lsblk
```
<img width="532" height="169" alt="image" src="https://github.com/user-attachments/assets/667d3f10-3b3a-490e-b63b-49857be2d82e" />

**Now, we Extend the Logical volume**

```
lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01
```
<img width="602" height="80" alt="image" src="https://github.com/user-attachments/assets/19052d5a-2c1b-44c3-873c-727dc2207250" />

**Logical volume is increased now**

```
lsblk
```
<img width="521" height="170" alt="image" src="https://github.com/user-attachments/assets/4891e8bc-8c7a-4641-9d1f-de956b77f396" />

```
df -h
```
**But df –h still shows the old value**

<img width="601" height="185" alt="image" src="https://github.com/user-attachments/assets/c5456025-5df6-4e4d-975b-a93f7d6d5cfa" />

**The last step is to resize the file system to extended 10 gb with right file format**

```
resize2fs /dev/mapper/vg_u01-lv_u01
```
<img width="602" height="128" alt="image" src="https://github.com/user-attachments/assets/e52b33f2-20e4-40f8-85c7-5a142085fa8d" />

## Finally, as shown in the screen below, running (df -h) confirms that the logical volume has been extended to the required size...

<img width="600" height="198" alt="image" src="https://github.com/user-attachments/assets/c2692786-4945-4e8c-a536-99ee3ed97e76" />

# THANKYOU!














