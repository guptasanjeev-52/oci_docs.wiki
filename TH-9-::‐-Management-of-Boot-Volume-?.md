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







   
