# Tags in OCI..

      Tags in OCI are metadata labels applied to cloud resources such as virtual machines, databases, storage buckets, and networks.
    Each tag consists of a tag namespace, a key, and a value, allowing you to group and classify resources according to your organization's needs.

   1.) It work's as a LABEL.

   2.) With the help of tags we can see which service is used to created and used by which user or which Group of users.

   3.) Benefits of attaching Tags...( Calculate the Cost.)
   
## Always create Tags in Root compartment.
  ( If you had created a Tag in the root level then you can attach at any level of compartment services.)

## So many Tags can be attached to a single services...

## Types of Tags in OCI

OCI mainly provides two types of tags::-

1.) **Defined Tags**::- Defined Tags are tags that are created and managed by an administrator through a Tag Namespace.
                     In simple words, the organization creates a standard list of tags that users can use.

Example 1 ::-                                       
Environment = Production
Environment = Development
Department = Finance
Project = ABC

Example 2 ::-
An administrator creates:
Tag Namespace: CompanyTags
Inside it:
Environment
Department
Project
Owner
Users can then apply these tags to OCI resources.

**Why Defined Tags are useful** ::- They provide standardization and better control across the organization.

For example, instead of different users creating:
Env = Prod
Environment = Production
environment = prod
the organization can define one standard tag:
Environment = Production

2.) **Free-form Tags** ::- Free-form Tags are simple key-value labels that users can add to OCI resources without creating a predefined tag namespace.
                            In simple words, they are quick and flexible labels.
Example::-
Owner = Sanjeev
Project = Testing
Location = Ashburn
Purpose = Demo
You don't need an administrator to create a tag namespace first.
Why Free-form Tags are useful
They are useful when you need to quickly add information to a resource without requiring a predefined tagging structure.

***

## Purpose of Tags in OCI

**Tags can be used for several purposes** ::-

1.) Resource Organization::- Tags help organize large numbers of OCI resources.

2.) Resource Identification::- They help identify what a resource is used for.
                    Example::- Project = Banking Application

3.) Cost Management::- Tags can help identify which project, department, or team is using cloud resources.
                        This can make cost tracking and reporting easier.

4.) Resource Management::- Tags help administrators find and manage resources more easily.

5.) Automation::- Tags can be used as information for automation and resource-management processes.

6.) Governance::- Defined Tags can help an organization maintain a consistent tagging structure.

7.) Ownership::- Tags can identify who or which team is responsible for a resource.
      Example::- Owner = Network Team

## Benefits of Tags in OCI

 **Better Organization** ::- Resources can be categorized according to project, department, environment, etc.

**Easy Identification** ::- You can quickly understand the purpose of a resource.

**Better Cost Tracking** ::- Tags can help associate resources with projects or departments for cost analysis.

**Improved Resource Management** ::- Administrators can manage large numbers of resources more efficiently.

**Better Governance** ::- Defined Tags help organizations maintain consistent naming and classification.

**Easy Searching and Filtering** ::- Tags make it easier to locate resources based on their assigned information.

**Automation Support** ::- Tag-based information can be used to support automated resource-management activities.

***

## creating Tags & Using it...

**Firstly , Log in to OCI and proceed further step by step...**

```
Burger menu >> Governance & Administration >> Tag Namespaces
```
<img width="1023" height="464" alt="image" src="https://github.com/user-attachments/assets/f705d64c-1494-4ac9-8481-a37f957b0592" />

**Select the Root compartment always**...

<img width="349" height="48" alt="image" src="https://github.com/user-attachments/assets/4814bdd2-6b62-476a-b818-070c3a67850e" />

**Click Create tag namespace**

<img width="604" height="289" alt="image" src="https://github.com/user-attachments/assets/ad03ced8-b650-43b8-82ba-c9c1ddc5bdaa" />

 **Enter Details >> Select compartment >> Namespace name >> Description >> Click create**

<img width="1014" height="415" alt="image" src="https://github.com/user-attachments/assets/1c1da687-0ab8-4c70-8349-9285934ff43a" />

<img width="174" height="76" alt="image" src="https://github.com/user-attachments/assets/7083843f-95da-45dd-92d0-db6475d42031" />

**Created**

<img width="1224" height="458" alt="image" src="https://github.com/user-attachments/assets/4ff80d99-c20d-42f8-8d8d-18bd7fc10aa0" />

**Click on the namespace name**

<img width="814" height="512" alt="image" src="https://github.com/user-attachments/assets/55271d13-346e-46d3-b4d7-58322cfce8c9" />

<img width="894" height="170" alt="image" src="https://github.com/user-attachments/assets/c4af8d9e-0211-4205-a547-a0ac67f79538" />

**Enter Tag Key Details**    Name >> Description...

**Always turn on Cost tracking ::- Cost-tracking tags are passed to the billing system to allow you to filter your bill and view usage by tag.**

<img width="991" height="401" alt="image" src="https://github.com/user-attachments/assets/b3676a5a-5005-41e9-a7c9-a2bf8e121875" />

## Tag Value Type

 1.) Static Value...

    **A Static Value means the tag has a fixed value, which is automatically assigned and cannot be changed by users.** (Rare used)

 2.) A List of Values...

    ** A List of Values allows users to select one value from a predefined list.** ( Always )

<img width="1269" height="312" alt="image" src="https://github.com/user-attachments/assets/5d295aee-d1dd-4d1d-b642-53184b4c8e80" />

**Click on Create**

<img width="207" height="87" alt="image" src="https://github.com/user-attachments/assets/1b88273b-ad99-432b-8704-ac5f979d331f" />

<img width="1296" height="476" alt="image" src="https://github.com/user-attachments/assets/a2fd9df2-bd2b-4fe1-b355-0d838cd5e570" />

***

## Apply Defined Tags to Resource...

```
Burger menu >> Compute >> Instances >> Open instance >> Click Tags
```
<img width="1092" height="421" alt="image" src="https://github.com/user-attachments/assets/1f37cf4b-d165-4c32-b114-3aac1726b6ed" />

<img width="1289" height="488" alt="image" src="https://github.com/user-attachments/assets/98adb92a-358b-4879-bc33-d3fa02621d40" />

**Add Defined Tag >> Select Namespace >> Select Key >> Select Value >> Click Add Tag**

<img width="1082" height="528" alt="image" src="https://github.com/user-attachments/assets/2086ef6d-615a-4b5a-a800-90ea2b3b98ec" />

### Tag added successfully...

<img width="1308" height="508" alt="image" src="https://github.com/user-attachments/assets/6363efb5-180d-49f9-a212-9b049723281a" />

# THANKYOU!























