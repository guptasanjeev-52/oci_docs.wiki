# firstly , Creating Two instancs in OCI...Then connecting step by step the instance in a putty and run below Command...

## Step by step...

```
Burger menu >>> Networking >>> Virtual cloud networks >>> VCN (hub-vcn) >>> Security.
```
<img width="622" height="386" alt="image" src="https://github.com/user-attachments/assets/68a112e3-e002-4643-9139-cad885595136" />
<img width="1123" height="446" alt="image" src="https://github.com/user-attachments/assets/d65faf12-b44b-4892-b307-33ae33aea4c0" />
<img width="1330" height="504" alt="image" src="https://github.com/user-attachments/assets/faed5719-9eb4-44b0-8ba6-798e3c139b58" />

**Default Given by OCI**

<img width="606" height="462" alt="image" src="https://github.com/user-attachments/assets/9248b2ac-3dc7-4f50-8570-7153dbe02ca6" />

**Security Rules..**

<img width="1284" height="455" alt="image" src="https://github.com/user-attachments/assets/43553920-d6f8-40fb-84a2-8aa2920f47b4" />

<img width="1318" height="329" alt="image" src="https://github.com/user-attachments/assets/e5c11db8-6fc6-4901-8184-da12fb80a74b" />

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

















