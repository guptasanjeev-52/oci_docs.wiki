# firstly , Creating Two instancs in OCI...Then connecting step by step the instance in a putty and run below Command...

## Main thing For (Connecting we always need PRIVATE IP) // (Login we always need PUBLIC IP)...

So, Connect the Private IP to the putty server...

Take it to the Root Level and then Run The Below Command to Know the Both Host IP's..

1st Instance...
```
hostname -i
```
<img width="654" height="293" alt="image" src="https://github.com/user-attachments/assets/b195b686-9cb3-4a51-aa76-ce0b02210602" />

2nd Instance...
```
hostname -i
```
<img width="535" height="320" alt="image" src="https://github.com/user-attachments/assets/cff30889-5af8-4733-87cb-a42e23f9eef6" />

## Now, Try to ping one instance to another instance in the same subnet...

```
ping (host IP)
```
<img width="1201" height="399" alt="image" src="https://github.com/user-attachments/assets/74e4b981-94ff-497d-aec2-0eae742e76a8" />

<img width="1191" height="324" alt="image" src="https://github.com/user-attachments/assets/04a1b2a4-ddef-46d4-9544-4ca6e3d7d6d2" />

**Go to OCI, click on burger menu and select VCN in Networking section..**

<img width="1330" height="527" alt="image" src="https://github.com/user-attachments/assets/41777a7f-88fe-4bb3-921f-0862543119b1" />

<img width="1365" height="366" alt="image" src="https://github.com/user-attachments/assets/e1358d56-d797-46ad-8405-bc6951d2afe8" />

















