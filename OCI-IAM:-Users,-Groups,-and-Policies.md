## Overview

This guide walks through a basic Oracle Cloud Infrastructure (OCI) Identity and Access Management (IAM) exercise: create a group, create a user, and grant access with a policy. Complete the steps in order so the policy is created in the correct compartment.

> **Before you begin:** Sign in to the OCI Console with permissions to manage IAM users, groups, and policies. Have the target compartment name ready, for example, st_practice.

## 1. Open the Default Domain

In the OCI Console navigation menu, open **Identity & Security** and select **Domains**. Choose the **Default** domain to manage users and groups.

<img width="979" height="585" alt="OCI Console showing the Default identity domain" src="https://github.com/user-attachments/assets/7ac1dba2-0c66-4e00-8f0f-7c234faa314f" />

If an access error is displayed, return to the Domains page and select **Default** at the top of the page before continuing.

## 2. Create a Group

Groups make it easier to assign the same permissions to multiple users. In the Default domain, open **Groups** and select **Create group**.

1. Enter a clear, descriptive group name.
2. Add a description if required by your naming standards.
3. Select **Create** to save the group.

<img width="979" height="154" alt="Groups page in the OCI Default domain" src="https://github.com/user-attachments/assets/297add49-a5ec-43a2-a52b-7cefb3a1c51b" />

<img width="979" height="359" alt="Create group form in OCI" src="https://github.com/user-attachments/assets/7339705d-35c1-45b2-950b-a048ba3dd2c8" />

<img width="979" height="424" alt="Newly created group in OCI" src="https://github.com/user-attachments/assets/31f99e1f-7062-42ca-9b81-87268ff0ed8a" />

## 3. Create a User and Add Them to the Group

Open **Users** in the Default domain and select **Create user**. Provide the user details requested by your environment, then add the user to the group you created in the previous step.

1. Enter the user’s name and email address.
2. Create the user.
3. Open the new user’s details and assign the required group membership.
4. Confirm the user receives any required sign-in or password setup instructions.

<img width="950" height="332" alt="Users page in the OCI Default domain" src="https://github.com/user-attachments/assets/928919eb-e248-4610-92f8-bcbcc0f2edfd" />

<img width="754" height="332" alt="Create user form in OCI" src="https://github.com/user-attachments/assets/635fc3d1-f3cd-443e-bf47-f558e7c422db" />

<img width="742" height="179" alt="User details in OCI" src="https://github.com/user-attachments/assets/ed1489f9-606d-43de-9977-e9aa1b17f5ed" />

<img width="940" height="34" alt="Group membership for the new OCI user" src="https://github.com/user-attachments/assets/9f48f6e9-5e5e-4d30-b2b4-ca46ca59cfaf" />

## 4. Create a Policy in the Correct Compartment

Policies define what the group can do. Navigate to **Identity & Security** > **Policies**, then select **Create policy**.

<img width="940" height="394" alt="Policy creation error in OCI" src="https://github.com/user-attachments/assets/d4d096ba-4f0b-4f01-b6c6-182a8f7a02de" />

### Troubleshooting: Policy Creation Error

A common cause of a policy-creation error is working in the wrong compartment. Before creating the policy, use the compartment selector and switch to the target compartment, such as **st_practice**.

<img width="853" height="377" alt="OCI compartment selector showing the target compartment" src="https://github.com/user-attachments/assets/7ac1dba2-0c66-4e00-8f0f-7c234faa314f" />

After switching compartments, select **Create policy** again. Enter a meaningful policy name and description, then add the policy statements required for the group.

<img width="951" height="377" alt="Create policy form in the selected OCI compartment" src="https://github.com/user-attachments/assets/21cf7e36-6014-4713-8b69-5430123da9b1" />

If the same error remains, verify that the selected compartment is still correct and that your account has permission to manage policies there.

<img width="935" height="445" alt="Policy error caused by an incorrect compartment selection" src="https://github.com/user-attachments/assets/424b51c2-75d5-4ad2-84aa-bdffab662f86" />

<img width="957" height="445" alt="OCI policy configuration after correcting the compartment" src="https://github.com/user-attachments/assets/66e4ccfb-18dc-4413-aecb-121c729cd297" />

## 5. Verify the Result

Confirm that the policy was created successfully and that it is scoped to the intended compartment. The user, group membership, and policy should now work together to provide the access defined by the policy statement.

<img width="951" height="442" alt="Successfully created OCI policy" src="https://github.com/user-attachments/assets/140e8ab2-1b1c-4151-b0c2-3144fbeb9d4a" />

## Quick Check

- The group exists in the Default domain.
- The new user belongs to that group.
- The policy is created in the intended compartment.
- The policy statements grant only the access required for the exercise.
