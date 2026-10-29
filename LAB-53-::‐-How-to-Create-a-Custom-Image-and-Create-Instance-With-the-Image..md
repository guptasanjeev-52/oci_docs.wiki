# Custom Image..

A Custom Image in Oracle Cloud Infrastructure (OCI) is a copy of an existing instance's boot disk that we can use as a template to create new instances with the same operating system and installed software.

(A custom image is like a master copy of a server. Instead of setting up a new server from the beginning, we can use this copy to create another server with a similar configuration.)

## We use custom images to ::-

- Create multiple instances with the same setup.
- Save time when creating new servers.
- Keep the operating system and installed software consistent.
- Reuse a tested server configuration.
- Deploy servers quickly in development, testing, and production environments.
- Recover or rebuild a server using a previously created image.

## What Can We Copy from a Custom Image?

**A custom image captures the operating system and the contents of the instance's boot volume at the time the image is created.**

## It Includes ::-
- Operating system files.
- Installed software and applications.
- System libraries and packages.
- System-level configurations and settings.
- Files stored on the boot volume.
- Application files and services installed on the boot volume.

## Important::- A custom image does not automatically copy every resource associated with the original instance. Separately attached block volumes, VCNs, subnets, security lists, load balancers, and other cloud resources are not included in the boot image itself.

## Most Common Use of a Custom Image?

The most common use is to create new instances with the same operating system, installed software, and basic server setup without repeating the entire installation process.

For example, if we have one web server with the operating system and web server software already installed, we can create a custom image from it and use that image to launch more web servers.

## Example of a Custom Image::-

Suppose we create an instance named "Web-Server-1" and install Linux and Apache web server software on it.
We then create a custom image from "Web-Server-1".
Using that image, we create "Web-Server-2".
Now, "Web-Server-2" can start with the same operating system and installed Apache software, reducing the time needed for setup.

## Difference Between a Standard Image and a Custom Image

**Standard Image**: An image provided by Oracle or another supported image publisher, typically used to install an operating system.

**Custom Image**: An image created from an existing instance's boot volume, allowing us to reuse its operating system, installed software, and boot-volume configuration.

**A custom image is a reusable template created from an existing OCI instance's boot volume. It helps us create new instances faster, maintain consistent server configurations, and avoid repeating the same software installation and setup steps.**

## IMPORTANT ::- A Custom Image is Created from an Instance's Boot Volume.
                 The Original Instance is Called the Source Instance.
                 The Image Can be Used to Launch Multiple New Instances.
                 Each New Instances Gets It Own Boot Volume, Attached Block Volume Data is Not Included in The Custom Image.
                 Creating a Custom Image from a Running Instance causes OCI to Shut Down and Restart that Instance.
                 Custom Images are Useful For Server replication, Application Deployment and Maintaining Consistent Configurations.

## Follow the step-by-step guide...

**Navigating to the Details page of the instance for which you want to create a Custom Image..**

**Click the Actions, select More actions, and then click CREATE CUSTOM IMAGE.**

<img width="1341" height="552" alt="image" src="https://github.com/user-attachments/assets/680360bf-041f-48f8-945e-c32a392d2127" />

**Select the Compartment where you want to create the Custom Image, provide a Custom Image Name, and click Create Custom Image.**

<img width="1280" height="390" alt="image" src="https://github.com/user-attachments/assets/eb062faa-e999-438a-bfd5-7fdc5b65955d" />
<img width="289" height="80" alt="image" src="https://github.com/user-attachments/assets/05e9f634-88ee-4d0e-96c8-ca4ccfa89599" />
<img width="1321" height="499" alt="image" src="https://github.com/user-attachments/assets/132ffd36-d55e-45b3-81c9-92b8bf220d61" />

**First, check the installed applications on the app server by running the command below.**

```
yum list installed
```
To check whether specific applications are installed, we use the following command.

```
yum list installed curl telnet firewalld httpd
```
```
yum list installed unzip
```
<img width="702" height="595" alt="image" src="https://github.com/user-attachments/assets/e317d1d4-8d4d-4688-8822-723a515278cb" />
<img width="726" height="156" alt="image" src="https://github.com/user-attachments/assets/dc0abb8a-4cdb-4a70-85c4-6858508abbba" />

## Creating a new Instance from the Custom Image..

**In the Image section choose Custom Image and choose the created Custom Image..**

<img width="1303" height="455" alt="image" src="https://github.com/user-attachments/assets/b7d55f4a-e558-4913-8884-aeaf1a97d08d" />
<img width="1363" height="464" alt="image" src="https://github.com/user-attachments/assets/b701fdfe-326b-4c05-a6e1-79886eefc1f9" />
<img width="1108" height="536" alt="image" src="https://github.com/user-attachments/assets/b0466b53-fd9b-4132-bd6d-ef22bd028398" />
<img width="1295" height="592" alt="image" src="https://github.com/user-attachments/assets/5436c0e4-04e9-4491-9aec-fce90a40d3e4" />
<img width="1301" height="516" alt="image" src="https://github.com/user-attachments/assets/83cd050c-2a3d-429b-b6e9-298a557b78dc" />

## 2nd Method..(For Creating a Instance directly From the Custom Image Section..)

<img width="1365" height="551" alt="image" src="https://github.com/user-attachments/assets/23ff968b-4792-40ff-ab03-33516ab2bc2e" />

## Testing..

```
yum list installed curl telnet firewalld httpd unzip 
```
```
systemctl status httpd
```
```
sudo netstat -plan | grep ':80'
```
<img width="802" height="209" alt="image" src="https://github.com/user-attachments/assets/a9ec4f4a-e2d8-4071-aa34-583dc9406e4a" />
<img width="903" height="122" alt="image" src="https://github.com/user-attachments/assets/9fcb1aa8-88eb-40f6-b51d-2e6a395752b3" />
<img width="679" height="531" alt="image" src="https://github.com/user-attachments/assets/7e5906b4-d434-45b5-893a-8d6fe8932547" />
<img width="827" height="199" alt="image" src="https://github.com/user-attachments/assets/fe9be4f0-0d20-4c3f-bfa8-5cdf1d0850da" />

## SUCCESFUL..

# THANKYOU!













