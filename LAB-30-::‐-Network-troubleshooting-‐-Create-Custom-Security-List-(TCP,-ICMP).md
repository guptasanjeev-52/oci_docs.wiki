# Steps for creating a custom security list...

```
Burger menu >>> Networking >>> Virtual cloud networks >>> hub_network_compartment (hub-vcn) >>> Security >>> Create Security List.
```
<img width="1222" height="480" alt="image" src="https://github.com/user-attachments/assets/eaf99946-b663-4428-90f1-19ed117e413c" />

**Fill up the Name and always choose Network hub compartment..**

<img width="930" height="481" alt="image" src="https://github.com/user-attachments/assets/538568dd-f185-41d2-b3b6-73a638d2692b" />
<img width="280" height="82" alt="image" src="https://github.com/user-attachments/assets/3aedf95e-8678-486c-877b-46d1627efd5f" />

<img width="1114" height="433" alt="image" src="https://github.com/user-attachments/assets/a26bb31f-c304-48c5-a5e3-4c543afd3490" />

```
Attaching security list to public subnet >>> Go to subnet >>> Select public subnet
```
<img width="1010" height="471" alt="image" src="https://github.com/user-attachments/assets/182c86f9-f164-499b-8c96-109f5073f7ca" />

```
Inside public subnet >> Go to security >> Click on Add security list >> Choose security list compartment and security list >> Click add
```
<img width="1088" height="507" alt="image" src="https://github.com/user-attachments/assets/dbde7d48-90b5-4203-b578-cc6ad5b46558" />

<img width="1281" height="350" alt="image" src="https://github.com/user-attachments/assets/bc4565da-809e-43f7-805b-b83cba69daab" />
<img width="1335" height="452" alt="image" src="https://github.com/user-attachments/assets/a2455acb-b685-4c64-a0ad-9bd310584488" />

## Now we are removing default security list in the public subnet... Because it will be Disturbed between two security list...

<img width="1113" height="400" alt="image" src="https://github.com/user-attachments/assets/d8a0236f-d28c-4c07-bd97-92fa5e7a3177" />

**After removing the default security list..we lost the SSH Connection...because our custom SL is empty by Both the rules...**

<img width="720" height="357" alt="image" src="https://github.com/user-attachments/assets/1514b1b1-10ca-46a0-91ad-5ae35de0f7ab" />

```
To establish again the SSH Connection we are adding the rule in security list >> Security list >> Click on add ingress rule
```
<img width="1278" height="517" alt="image" src="https://github.com/user-attachments/assets/a77d2926-fd0d-4e50-a13c-f7b94b0478dc" />

**Now , Firstly we are Adding the Ingress Rule... fill up all Details**


















