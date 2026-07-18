# Steps to Resize Block Volumes...

## Firstly , Open the OCI Console and Click on Burger Menu...
```
Burger Menu >>> Block Volumes 
```
<img width="905" height="514" alt="image" src="https://github.com/user-attachments/assets/41876a18-4956-4220-8029-92c71c52a90d" />

### In The Block Volumes click on the three Dots in the last and Select the EDIT option...

<img width="1341" height="558" alt="image" src="https://github.com/user-attachments/assets/fd64736c-32ac-4039-a638-968d286f74ee" />

### Click on the upside arrow on the Block volume size upgrade it how much you want to increase the SIZE...we are Increasing by 20GB and Update IT.

<img width="1070" height="525" alt="image" src="https://github.com/user-attachments/assets/22d27236-2cd2-4b40-9a28-1cc97e473542" />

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

<img width="652" height="205" alt="image" src="https://github.com/user-attachments/assets/3d6e1806-75fa-4452-a21d-88b138ac6586" />

### RUN the COMMAND in the putty Configuration (current size of the specific disk)...
```
lsblk -ap /dev/sdb | head -2
```


<img width="604" height="54" alt="image" src="https://github.com/user-attachments/assets/6d4ef77c-54b3-416c-a241-51c9a4c55815" />

```
sudo dd iflag=direct if=/dev/oracleoci/oraclevd<paste device suffix here> of=/dev/null count=1
echo "1" | sudo tee /sys/class/block/`readlink /dev/oracleoci/oraclevd<paste device suffix here> | cut -d'/' -f 2`/device/rescan
```
## Now, EDIT the copied rescan command according to the current requirement (i.e., which disk we want to upgrade)

```
sudo dd iflag=direct if=/dev/sdb of=/dev/null count=1
```
```
echo "1" | sudo tee /sys/class/block/sdb/device/rescan
```




