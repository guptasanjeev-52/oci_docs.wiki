# Cloud Advisor ::-

**Oracle Cloud Infrastructure (OCI) Cloud Advisor is a service that analyzes cloud resources and provides recommendations to improve cost savings, performance, security, and availability.**

**(Cloud Advisor checks our cloud environment and suggests what we can improve, where we can save money, and how we can use our resources more efficiently.)**

Example: If a block volume is not attached to any instance, Cloud Advisor may recommend deleting it or attaching it to a resource if it is still required.

## Why do we use Cloud Advisor ::-

We use Cloud Advisor to:
Reduce unnecessary cloud costs.
Improve the performance of cloud resources.
Identify unused or underutilized resources.
Improve the availability of applications.
Identify possible security improvements.
Get recommendations for better cloud resource management.
Estimate potential cost savings where supported.
Example: If a compute instance has more resources than it needs, Cloud Advisor may recommend changing its size to reduce costs.

## How does Cloud Advisor work ::-
Cloud Advisor scans our OCI tenancy and analyzes available resource information to identify possible improvements.
The **general workflow** is:
Scan Resources → Analyze Data → Generate Recommendations → Review → Implement → Verify

Cloud Advisor generally scans the tenancy daily. Some recommendations need additional usage data before they can be generated.
The available recommendations depend on the resources, configuration, permissions, and collected data in the tenancy.

## Main recommendation categories ::-

**Cloud Advisor provides recommendations in several areas.**

A.) **Cost Management** ::-
These recommendations help us reduce unnecessary cloud spending.
Examples:
Identify idle compute instances.
Identify unattached boot volumes.
Identify unattached block volumes.
Recommend suitable compute sizes.
Reduce unnecessary resource costs.

B.) **Performance**
These recommendations help improve the performance of cloud resources.
Examples:
Right-size compute instances.
Improve block volume performance settings.
Identify resources that may need additional capacity.
Enable monitoring where required.

C.)**High Availability** ::-
These recommendations help improve the availability and reliability of applications and resources.
Examples:
Enable object versioning where appropriate.
Enable object replication where required.
Identify configuration improvements that can help protect data and support recovery.
Note: The exact recommendations available depend on the resources in your tenancy.

## Some examples of Cloud Advisor recommendations?
Right-size compute instances.
Delete or attach unused boot volumes.
Delete or attach unused block volumes.
Enable performance auto-tuning for detached volumes.
Enable monitoring on compute instances.
Enable object versioning.
Enable object replication where appropriate.
Improve resource configurations to reduce costs or improve availability.
Important: Cloud Advisor provides recommendations, but we must review them before making changes.

**IAM Policies**::-
IAM policies control what users and groups can access or manage in OCI.
Cloud Advisor may require permissions for the Optimizer API family and, depending on the operation, additional resource-action or resource-metadata permissions.
An administrator should review the existing policies before adding new ones.
For example, Oracle documents policy statements using the following general pattern:
Allow group <group_name> to manage optimizer-api-family in tenancy
Replace <group_name> with the actual IAM group name.
Important: Do not add broad permissions unnecessarily. Use the minimum permissions required for the task and follow Oracle's current documentation for the exact policy requirements.

**Real-Life Example** ::-
Suppose a company has 20 compute instances in OCI.
Some instances are using more resources than they need, and a few volumes are no longer attached to any instance.
Cloud Advisor may recommend right-sizing the compute instances and reviewing the unattached volumes.
The administrator checks each recommendation, confirms which resources are genuinely unnecessary, implements the appropriate changes, and verifies the results.
This can help the company manage its cloud environment more efficiently and reduce unnecessary spending.

**Conclusion**::-
OCI Cloud Advisor is a useful service for identifying opportunities to improve cost management, performance, security, and availability.
It analyzes cloud resources and provides recommendations that help administrators make better decisions.
By reviewing recommendations, implementing suitable changes, and verifying the results, we can manage OCI resources more efficiently.

```
Burger Menu >>> Governance & Administration >>> Cloud Advisor >>> Recommendations
```

<img width="878" height="480" alt="image" src="https://github.com/user-attachments/assets/fb60266b-f3d8-403a-bea6-d3d79bb5653f" />
<img width="1341" height="512" alt="image" src="https://github.com/user-attachments/assets/b8876aa7-a46d-48af-a287-6eb67cb437ea" />
<img width="321" height="300" alt="image" src="https://github.com/user-attachments/assets/431b2d42-d6bb-482e-9f3f-305765faa269" />

<img width="1364" height="502" alt="image" src="https://github.com/user-attachments/assets/47c1edbd-5b69-48b0-a05f-59e37052c7f4" />
<img width="1066" height="420" alt="image" src="https://github.com/user-attachments/assets/fbebc662-56b3-4a1b-8a20-e1f9f8fb2f8e" />

<img width="1340" height="575" alt="image" src="https://github.com/user-attachments/assets/72be7807-1ead-4e88-9306-71f1f09f361b" />

# THANKYOU!
















