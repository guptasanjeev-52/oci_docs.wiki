# BOOT VOLUME...
### A Boot Volume is a storage device that contains the operating system, or image, that's used to boot a compute instance. In Linux everything is a file, directory or device files and to boot a Linux OS, boot volume should follow the same notion. Filesystem Hierarchy Standard (FHS) defines the structure of these file, directory, and device files in UNIX-like operating system (eg. Linux OS).

## LINUX FILE SYSTEM...

### 1.)  /: (bin) This is the root directory which is considered as the top-level directory in the hierarchy because this is the main-entry point to the volume. Only root user have privilege to modify the content of this directory.

<img width="485" height="67" alt="image" src="https://github.com/user-attachments/assets/f0f381c0-178d-448f-b2ce-fec37e3bcfd0" />

### 2.) /root: This is the home directory for root user which is inaccessible to non-root users.

<img width="693" height="61" alt="image" src="https://github.com/user-attachments/assets/c0248086-4506-411c-8a63-774e321f38fc" />

<img width="408" height="58" alt="image" src="https://github.com/user-attachments/assets/b1328ac3-e884-4832-8227-0902d938665e" />

<img width="601" height="78" alt="image" src="https://github.com/user-attachments/assets/e4e030f6-7083-4c0d-af4c-e49247eedbfb" />

### 3.) /home: This directory is block volume which is reserved for all non-root users where for each user there is a subdirectory inside /home directory which is only accessible to the root user and the owner of that subdirectory.

<img width="302" height="37" alt="image" src="https://github.com/user-attachments/assets/2b289699-29d7-4fb1-a551-a18bbc6bd89e" />

### 4.) /bin (shortcut for /usr/bin): This stands for binaries and this directory contains executables (command binaries) that are needed to boot, repair, and recover the OS. So, it's accessible to all users.

<img width="622" height="283" alt="image" src="https://github.com/user-attachments/assets/2fc5ef28-8f56-4be4-b405-6a8335d13be4" />

<img width="525" height="389" alt="image" src="https://github.com/user-attachments/assets/a6e47319-a70c-422b-a978-c2c07149e931" />

### 5.) /sbin (shortcut for /usr/sbin): This stands for system binaries and this directory contains executables (command binaries) which can only be used by root users to configure, maintain, and troubleshoot the OS.

<img width="487" height="285" alt="image" src="https://github.com/user-attachments/assets/0bf5eec3-f640-44c1-91b9-ae8431f279e0" />

### 6.) /proc: This stands for process information and unlike other directories it's not a real directory istead it's a virtual file system created inside RAM due to which it is volatile. Process are denoted by process id and Hardware and Kernel Data are text files.

<img width="589" height="308" alt="image" src="https://github.com/user-attachments/assets/aeb4e4a7-49fd-44c0-8f40-4127691c7d01" />

### 7.) /boot: This directory is responsible for booting an OS which means it contains Linux Kernel, Initial RAM Filesystem, bootloader configuration, etc.
Linux Kernel: manages hardware and system resources
Initial RAM Filesystem: volatile compressed root filesystem that loads actual root filesystem and after mounting it vanishes from memory
bootloader configuration: tells the bootloader where the kernel is and what options to pass, eg. GRUB & efi

<img width="562" height="216" alt="image" src="https://github.com/user-attachments/assets/456bf1ca-9a0b-46ef-8d03-3e4b7c450677" />

### 8.) /dev: This directory contain device files which act as an interface between software and hardware like hard disk, printer and audio devices. Data is transmitted into hardware in two ways blocks (hard drive) and characters (mic & speaker).

<img width="593" height="368" alt="image" src="https://github.com/user-attachments/assets/6a767e28-139b-490c-8aff-3167b67b3add" />

<img width="584" height="270" alt="image" src="https://github.com/user-attachments/assets/629a5cba-f195-4008-8696-b0d70c59255d" />

### 9.) /mnt: This is mount directory where system administrator manually mount temporary filesystem like physical or virtual data storage device.

### 10.) /media: This is a directory where OS dynamically mount the removal data storage device temporarily and unmount when removed.

### 11.) /etc: This directory contains system-wide editable text configuration files responsible for managing the system.

<img width="586" height="396" alt="image" src="https://github.com/user-attachments/assets/de4f2349-29bd-4010-863c-3778a2e0c0c5" />

%% **cat /etc/passwd**: It keeps essential information(users and their default shells) about all user accounts on the system %%

<img width="582" height="399" alt="image" src="https://github.com/user-attachments/assets/0579542c-8f27-4270-956a-989231214feb" />

%% **cat /etc/fstab**: The file system table is a configuration file that guides the system how to mount and integrate a physical or virtual storage device into actual FSH at boot time.%%

<img width="582" height="397" alt="image" src="https://github.com/user-attachments/assets/afb51b99-cfa6-41a2-961a-c906b2411609" />

%% **cat /etc/hosts**: This configuration file is used to map IP Addresses to hostnames which acts as a local DNS resolver and hence it's mostly used in local development.%%

<img width="595" height="100" alt="image" src="https://github.com/user-attachments/assets/3e76bc94-3b68-4c66-9386-0e5c19c88553" />

### 12.) /srv: It stands for **service** and this directory store **site-specific data** that is served by the system in simple language this directory is responsible for storing the data and files that our system (server) is actively serving to others.

**Web Servers**: /srv/www (store HTML, CSS, and PHP files)
**FTP Servers**: /srv/ftp (store files available for download via File Transfer Protocol)
**Version Control**: /srv/git (to host git repository)
**File Sharing**: /srv/samba or /srv/nfs (local network file sharing)

### 13.) /sys: It stands for system and this directory is a virtual filesystem that provides an interface (information about connected hardware devices, their drivers, and their hierarchical relationships) to the Linux kernel by generating files dynamically in RAM by the kernel on system boot.

### 14.) /lib: It stands for libraries and this directory stores shared library files that are required for binary files located in /bin & /sbin to work efficiently by avoiding duplication of code. The libraries are in .so extension which is short for Shared Object.

### 15.) /tmp: It stands for temporary and this directory temporarily store files which are created by OS and running applications. On modern Linux distributions this temporarily created data is wiped out when rebooted. Often /tmp is mounted as tmpfs (Temporary File System) which means it is stored in RAM.

### 16.) /usr: Historically it stands for User (user home directories were stored) but today it stands for Universal System Resources or Unix System Resources and its primary purpose is to store read-only, sharable data, programs, and libraries for normal users and system after booting.

* /usr/bin: /bin point towards this actual directory
* /usr/sbin: /sbin point towards this actual directory
* /usr/lib: /lib point towards this actual directory
* /usr/local: A safe playground for administrators which is essential for installing software locally (self compilled software from source code) so that any official system update never modifies these locally installed applications. It creates a separate environment for locally installed applications by mirroring the structure of rest of the system (containing /usr/local/bin, /usr/local/sbin, /usr/local/lib, etc) so that when system is updated it shouldn't touch this /usr/local directory.

### 17.) /var: It stands for variable and this directory stores variable data which is expected to constantly change as the system runs. Directories like /usrand /bin are for static and read-only files (actual software programs), /var is where those programs write their ongoing, operational data.

* /var/log: stores log file generated by OS, kernel, and various applications
* /var/spool: stands for Simultaneous Peripheral Operations On-line which stores data that is queued up and waiting to be processes by a specific program and once the data is processed it gets deleted.
* /var/tmp: stores temporary files that take long time to generate on the disk unlike /tmp which stores it in RAM this way the data survive reboots.

### 18.) /opt: stands for optional which stores third-party pre-compilled softwares that doesn't fit into Linux hierarchy. It is different from /usr/local because it is for softwares which is self-compiled and follows Linux hierarchy(/lib, /bin, etc) while /opt is pre-compiled third-party which wants to keep its all files in single directory.

### 19.) /run: It stores runtime state data for running background application's and system services in RAM and mount it as tmpfs in this directory.

***

## MAINTAINENCE OF FILE SYSTEM...

#### Among all above file systems we can only do maintenance operations in below file systems

1.) /home

<img width="556" height="168" alt="image" src="https://github.com/user-attachments/assets/765f765c-df73-4184-bf81-b95be03fedef" />

2.) /tmp

<img width="538" height="167" alt="image" src="https://github.com/user-attachments/assets/d9de8bf0-9516-4b41-84ad-39e82b9b7f23" />

3.) /var: we only do maintenance of log & tmp file.

<img width="509" height="322" alt="image" src="https://github.com/user-attachments/assets/a87d6f8d-a53a-4c8a-ba26-03bd1b0747d9" />

<img width="551" height="438" alt="image" src="https://github.com/user-attachments/assets/1949e1cd-7f1c-46f1-8169-120273fe2d57" />

* ) last 10 lines of log file in secure
```
tail secure
```
<img width="536" height="290" alt="image" src="https://github.com/user-attachments/assets/fb80ab43-be6b-4177-83c8-83e7f6da9d5a" />

* ) last 100 lines of log file in secure
```
 tail -n 100 secure
```
<img width="552" height="438" alt="image" src="https://github.com/user-attachments/assets/adc6ab43-16fd-455c-97fc-6494ea514a42" />

(Note : In log file system we only do maintenance of old backup files in secure and messages under /var.)

<img width="553" height="433" alt="image" src="https://github.com/user-attachments/assets/9c00807c-d383-4ae3-a218-47ba220b0664" />

### For removing backup files in secure/messages...
```
rm -rf secure.bkp01012024
```
<img width="547" height="432" alt="image" src="https://github.com/user-attachments/assets/15651492-65d7-4834-aeb1-23cac827f08e" />

#### FILE DELETED.

# THANKYOU!













   
