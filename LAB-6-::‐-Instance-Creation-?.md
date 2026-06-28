# What is INSTANCE ?

### In the terms of cloud INSTANCE is just a computer, which we create Virtually in cloud,we cannot touch / just we can work in the cloud only. Its very flexible also...While creating the Instances we can choose  SIZE , MEMORY , SPEED all the terms which are related to create a instance/server.
(_ Main Thing is that we can choose all the parameter's as of your NEED_ )

# [From Zero Now we will Learn How to Create a Instance/Server....]

### Firstly Open and sign in to oracle cloud..

### Now, Click on the Burger Menu (Navigation menu) on the Right side of Screen..

## Scroll Down and Click on the COMPUTE & Now Click on the INSTANCES..

<img width="532" height="418" alt="image" src="https://github.com/user-attachments/assets/bbcb12a0-8e8c-4055-a42a-3c2497a7fa5a" />

### Select Compartment... (hub_compute_and_storage_compartment)

<img width="807" height="310" alt="image" src="https://github.com/user-attachments/assets/f0bedeaf-1278-4dff-bbd0-290e7936f992" />

### After Selecting the Compartment... Now Click on the CREATE INSTANCE

<img width="546" height="169" alt="image" src="https://github.com/user-attachments/assets/5881b1f3-4e43-4c91-8f69-40392a6b81bb" />

### Fill up the Basic Information..
      **Give the Name Of Instance**..

<img width="942" height="309" alt="image" src="https://github.com/user-attachments/assets/343e2ee0-23c2-421f-b030-48d2a438bfe6" />

### In placements there is an option to choose the AD...if there is any special requirment to select the AD then you are free to choose...otherwise AD-1 by default it is selected...

<img width="1314" height="266" alt="image" src="https://github.com/user-attachments/assets/bf354e6e-e28e-4ee5-a7dd-0f61325a9b36" />

### Advanced options...

1.) **On Demand Capacity** ::- It is the most popular and Widely usable Capacity. (Industry use Mostly).
                         In this type of capacity you have to **pay only whatever services you are serving/using**.
                        Main Thing [**If you are Destroying / Terminating capacity you are not liable to pay**]

2.) **preemptible Capacity** ::- Mostly NO one use it , these are the servers, which are already retired..
                               (some of the cloud service providers give the facility to use the retired servers)
                             It is used by the small companies/organization who are doing for TEST purpose. (Not Reliable).

3.) **Capacity reservation** ::- DIFFICULT TO USE (NOT IN DEMAND)...For use of any of services you have to inform the provider in Advance then only you          
                                can use the servers (At the time instantly you can't take the services instantly)
                               (ex:- Business grow gradually ,industries face problems if they can't get the services instantly.) 

4.) **Dedicated Host** ::- we will be Assigned by the Entire server...(It contains 200/300 CPUs , 20-30 GB memory) Big Giant server ( It's very Costly)     
                           Only used by the BIG Industries/Organization. 

5.) **Compute Cluster** ::- It's n NEW option , Not used Mostly (Right Now) also , they have good CPUs and Large Memories/Advance kind of Hardwares.
                            It's growing gradually (It can be used by After Few years..) **IT's Very Costly Also.**

### Change the Image and choose the ORACLE LINUX image... and in downside click on the select image..
    Avoid choosing First/superior image Everytime because it is always in a Testing Face...

<img width="1317" height="586" alt="image" src="https://github.com/user-attachments/assets/a17687b3-cfdf-4f1a-8ec7-c5870e4a9731" />

<img width="1070" height="525" alt="image" src="https://github.com/user-attachments/assets/e86bcd62-8652-486d-bb8a-ed0f4beb573c" />

### Change the Shape::- It is like selecting no. of CPUs & Memories...

<img width="1020" height="335" alt="image" src="https://github.com/user-attachments/assets/117aad61-544c-4660-aad8-1fb5e193b145" />

<img width="538" height="238" alt="image" src="https://github.com/user-attachments/assets/4e2feb33-b936-4655-8422-7dd25e28b795" />

<img width="1065" height="431" alt="image" src="https://github.com/user-attachments/assets/68da5db2-259c-4f27-af0f-1afd6210678b" />

<img width="1005" height="390" alt="image" src="https://github.com/user-attachments/assets/958fd7bd-98db-446b-bb07-ac42c7a84d22" />

### Security::- By Default all the options are selected...

<img width="1001" height="352" alt="image" src="https://github.com/user-attachments/assets/36d403f4-4dc1-4893-b6da-fe155e34d5ff" />

### NETWORKING ::- select hub_network_compartment & Automatically hub_vcn is provided by the OCI.

<img width="912" height="355" alt="image" src="https://github.com/user-attachments/assets/da87e319-4387-4ade-8baf-50478e726a92" />

SELECTING PUBLIC SUBNETs..

<img width="907" height="183" alt="image" src="https://github.com/user-attachments/assets/d369fc3f-f9fc-4223-9020-6c9e690d5449" />

THEN,

<img width="452" height="352" alt="image" src="https://github.com/user-attachments/assets/c4887f7f-c9a6-43ca-b08a-10afd2740f23" />

### SSH KEYS ::- In this you will Get a Pair of Key which Help to Login into the Servers.( At the first time we have to create it Compulsorily)
                In this there are two keys PUBLIC | PRIVATE Key. (Both are required to login the server)
                  Both Keys are different to each Other..known As ** A SYMETRIC KEYS**

<img width="969" height="449" alt="image" src="https://github.com/user-attachments/assets/a8aa3acd-c108-4e6f-ad4e-5ab83abdd747" />

### Boot volume ::- RAM OF THE COMPUTERS.

<img width="1143" height="390" alt="image" src="https://github.com/user-attachments/assets/7e9fa76c-fe55-4b6b-ba19-6f0e2951507f" />

### CLICK on CREATE and finalise it...

<img width="1307" height="521" alt="image" src="https://github.com/user-attachments/assets/6889ddba-5f1d-4f55-90b4-f0e11da30b5b" />

### INSTANCE Creation is in Progress...

<img width="1285" height="492" alt="image" src="https://github.com/user-attachments/assets/8dfad314-8104-4294-b3d7-0ff2fca8b7c1" />

<img width="1304" height="479" alt="image" src="https://github.com/user-attachments/assets/f57778a4-30df-459c-aef8-42c442f9d870" />

### HENCE INSTANCE CREATED...

<img width="1344" height="483" alt="image" src="https://github.com/user-attachments/assets/143d916b-09ee-48a7-a19c-445c41b435ad" />

# THANKYOU!









                                 
     





