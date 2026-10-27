# Network Component Alert..

## A Network Component Alert is a Notification that informs us When there is a Problem or Unusual Activity in a Network Component.

**(A NCA is a Warning that tells us When Something is wrong with a network component so we can Check and Fix the Issue.)**

## Network Components Include Routers, Switches, Gateways and Network Interfaces.. If any Component stops working Properly or Experiences a Network issue, an alert helps us identify the Problem.

**1.) To Identify Network Problems Quickly.**

**2.) To Monitor Network Components.**

**3.) To reduce Network Downtime.**

**4.) To help the Team Troubleshoot and Fix Issues.**

**If a Network Interface Stops Working or a Router becomes unavailable, the system may Generate an alert to notify the Administratior.**

```
Burger Menu >>> Observability & Management >>> Events Service >>> Rules.
```
<img width="899" height="473" alt="image" src="https://github.com/user-attachments/assets/80c90bbe-ea95-409b-a623-98774f7fac3a" />

## Create a Rule in a ROOT COMPARTMENT (Always)

1.) Display Name/Description ::- Network_health_issue.

2.) In the Rule Conditions section:

o Condition: Event Type.

o Service Name: Networking.

o Event Type: Select the all following Necessary from the list::-

 Security List - Update Begin

 Route Table - Update Begin

 Network Security Group - Update Begin

3.) Define the Action (Notification).

This tells OCI what to do when the rule is triggered.

Under Actions::-

o Action Type: Notifications.

o Compartment: Select the compartment where your Topic exists.(ROOT COMPARTMENT)

o Topic: Select the topic you created earlier.

## Click Create Rule.

<img width="681" height="283" alt="image" src="https://github.com/user-attachments/assets/fd4b0ceb-cd9d-48ef-8bf6-fcf82886d04a" />
<img width="994" height="290" alt="image" src="https://github.com/user-attachments/assets/7334372d-b863-4026-bf06-d83c9ba4e1ef" />
<img width="1289" height="314" alt="image" src="https://github.com/user-attachments/assets/f3865566-8361-44e7-9eb9-89e025560b6a" />
<img width="1295" height="387" alt="image" src="https://github.com/user-attachments/assets/19809673-3182-4597-b369-17c820d16636" />
<img width="354" height="75" alt="image" src="https://github.com/user-attachments/assets/c5635597-22bf-4b22-8d46-9be7c31cefdb" />
<img width="872" height="468" alt="image" src="https://github.com/user-attachments/assets/ac1a72cb-1b62-4caa-8fec-e80b57ff0656" />

# THANKYOU!











