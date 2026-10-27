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

