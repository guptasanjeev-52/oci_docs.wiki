# Performance Monitoring and Alerting for CPU, Memory of Instance ?

## Firstly open the OCI console and then follw the guide step by step...
```
Burger menu >>> Observability & Management >>> Alarm Definitions (under Monitoring) >>> Create alarm
```
<img width="998" height="492" alt="image" src="https://github.com/user-attachments/assets/24c9864c-0e7a-4d33-a551-891079cb5cd8" />

### Second Step...

```
Burger menu >>> Compute >>> Instances >>> instance details >>> Monitoring >>> CPU/Memory Utilization >>> Actions
```
<img width="1323" height="586" alt="image" src="https://github.com/user-attachments/assets/ea22193c-cf06-48e6-85c9-9db1598821a8" />

<img width="820" height="373" alt="image" src="https://github.com/user-attachments/assets/67b6df70-7018-4f72-ad19-948663d498e1" />

## Creating Alarm for CPU Utilization.

** 1.) Fill up the Alarm name & Alarm summary & select the Creation (BASIC) Mode.**

<img width="1300" height="462" alt="image" src="https://github.com/user-attachments/assets/5295aee9-00cd-47ee-8186-2fe5382fa6f7" />

**2.) Fill up the metric description.**

<img width="886" height="471" alt="image" src="https://github.com/user-attachments/assets/6e6e8707-2834-485d-b485-ba701dae767c" />
<img width="827" height="166" alt="image" src="https://github.com/user-attachments/assets/a153f15b-9ab3-4dfa-b9b0-794ea17bc888" />

**3.) Fill up Trigger rule 1. **

<img width="1224" height="458" alt="image" src="https://github.com/user-attachments/assets/06e44f62-cf0c-453e-98be-1ae0dc0bb2b8" />
<img width="1264" height="222" alt="image" src="https://github.com/user-attachments/assets/b23545b2-0f00-442c-8c21-590294c6b618" />

**4.) Fill up Define alarm notification. select (ALWAYS) ROOT COMPARTMENT.**

<img width="962" height="534" alt="image" src="https://github.com/user-attachments/assets/7ff298f0-f747-4e08-adae-0ec3a99efc24" />

**5.) Select group notification and Send formatted messages. **

<img width="582" height="478" alt="image" src="https://github.com/user-attachments/assets/f02816f3-f72a-4e14-b104-f43664b48191" />

**6.) Enable the Alarm and review the details and Create IT..**

<img width="595" height="99" alt="image" src="https://github.com/user-attachments/assets/b0181821-8623-4cb9-9e74-6c4d5c8f4f32" />

<img width="1314" height="488" alt="image" src="https://github.com/user-attachments/assets/0a645d28-e824-49bb-99b5-27bb11dcd3e7" />

**CREATED.**

<img width="1348" height="573" alt="image" src="https://github.com/user-attachments/assets/4b12f07a-b47c-49f7-97a7-30512c5f728a" />

<img width="1336" height="504" alt="image" src="https://github.com/user-attachments/assets/cf0fa509-1a0d-485a-ac72-c2d8fead25f1" />

## Creating Alarm for Memory Utilization.

<img width="1318" height="580" alt="image" src="https://github.com/user-attachments/assets/7c063bfa-9bd4-44b8-910c-c4daaec0de73" />

** 1.) Fill up the Alarm name & Alarm summary & select the Creation (BASIC) Mode.**

<img width="1317" height="525" alt="image" src="https://github.com/user-attachments/assets/622e6d37-8f83-4139-b855-aa96576a71a6" />

**2.) Fill up the metric description.**

<img width="870" height="456" alt="image" src="https://github.com/user-attachments/assets/c263e6f5-8130-4b50-86bf-c7060123ce7f" />
<img width="842" height="83" alt="image" src="https://github.com/user-attachments/assets/5761091d-af2e-4d54-8099-5a56a793ba72" />

**3.) Fill up Trigger rule 1. **

<img width="845" height="388" alt="image" src="https://github.com/user-attachments/assets/ee73a3aa-94ba-445c-9c88-ae0dea41503f" />
<img width="1305" height="429" alt="image" src="https://github.com/user-attachments/assets/60c4cec0-eca4-44af-8b10-91f51d249cbf" />

**4.) Fill up Define alarm notification. select (ALWAYS) ROOT COMPARTMENT.**

<img width="914" height="473" alt="image" src="https://github.com/user-attachments/assets/fe08c482-1e62-4381-b0a3-ae90ac59e872" />

**5.) Select group notification and Send formatted messages.**

<img width="690" height="515" alt="image" src="https://github.com/user-attachments/assets/f074828b-a9c3-42fb-96f1-44ad6e598cd4" />

**6.) Enable the Alarm and review the details and Create IT.**

<img width="624" height="93" alt="image" src="https://github.com/user-attachments/assets/e03dc975-2a35-40b7-9e21-f87b4dc8a721" />
<img width="1339" height="527" alt="image" src="https://github.com/user-attachments/assets/0c3e66a5-4a60-44a6-9661-2dd189534801" />

**CREATED.**

<img width="1326" height="550" alt="image" src="https://github.com/user-attachments/assets/fe2ab93b-4ff8-4fb3-a8d0-faa23f04e2fa" />

<img width="1348" height="522" alt="image" src="https://github.com/user-attachments/assets/224e9ae6-02bc-40ce-8f82-a91cc87589f5" />

***

## when you receive notication regarding high utilization?
   
   **Firstly watch the matrics... or immediately you can increase the NO.of CPU's and Memory of INSTANCE..**
```
Burger menu >>> Compute >>> Instances >>> instance details >>> Actions >>> More actions >>> Edit
```
<img width="1259" height="449" alt="image" src="https://github.com/user-attachments/assets/3e35a16b-0f66-4102-af6b-3511d1c469c8" />

**SCROLL DOWN & CLICK ON THE SELECTED FLEX SHAPE**
**Increase Number of OCPUs or Amount of memory as required**

<img width="1054" height="526" alt="image" src="https://github.com/user-attachments/assets/7379e2a0-913e-4cf6-a0e6-c1cc96296a46" />

CLICK ON THE {SAVE CHANGES} & REBOOT the INSTANCES.

<img width="279" height="54" alt="image" src="https://github.com/user-attachments/assets/3e0accbf-fb71-4be5-b2dd-a3202dc0cfe3" />

<img width="1064" height="541" alt="image" src="https://github.com/user-attachments/assets/79b301c3-66fd-4c3e-bb0c-335f90d8097f" />

# THANKYOU!








