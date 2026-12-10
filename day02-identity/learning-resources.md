
# Day 2 – Identity and Access Management

**Date:** 3 December 2026
**Sprint:** 1
**Topic:** Microsoft Entra ID

Today’s focus was on understanding how Azure manages identities and controls access to resources. I collected resources covering users, groups, service principals and managed identities, along with the practical Microsoft Entra ID exercises.

## 1. YouTube videos referred to

### 1. Create, configure, and manage identities – Microsoft Learn

https://www.youtube.com/watch?v=UUkshXoGOD8

This is part of Microsoft's AZ-104 training series.

Topics covered:

- Microsoft Entra ID fundamentals.
- Creating and managing users.
- Creating and managing groups.
- User identity management.
- Multifactor authentication and access management.

### 2. Learn Live – Create, configure, and manage identities

https://www.youtube.com/watch?v=vYs2Fz9LmzU

This session goes through identity management with practical explanations.

Topics I wanted to focus on:

- How users and groups are managed.
- Group membership and permissions.
- Managing identities centrally.
- Controlling access to organisational resources.

## 2. Microsoft Learn documentation

### Microsoft Entra ID fundamentals

https://learn.microsoft.com/en-us/entra/identity/

The main reference for understanding Microsoft's identity and access management service.

### Create, configure, and manage identities

https://learn.microsoft.com/en-us/training/modules/create-configure-manage-identities/

Covers:

- Creating and managing users.
- Creating and managing groups.
- Assigning users to groups.
- Managing licenses.
- Understanding identity lifecycle.

### Manage identity and access in Microsoft Entra ID

https://learn.microsoft.com/en-us/training/paths/manage-identity-and-access/

A broader learning path covering identity management, subscriptions, users, groups and application access.

## 3. Service principals

### Application and service principal objects

https://learn.microsoft.com/en-us/entra/identity-platform/app-objects-and-service-principals

This helped me understand the difference between an application registration and its service principal.

A service principal represents an application's identity in a particular tenant. It can be granted permissions to access resources.

This is particularly relevant when applications or automation scripts need to authenticate without using an employee's personal account.

## 4. Managed identities

### What are managed identities for Azure resources?

https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview

Managed identities allow Azure resources to authenticate to supported services without storing credentials such as passwords or client secrets in application code.

I focused on the two types:

- System-assigned managed identity.
- User-assigned managed identity.

### Create a user-assigned managed identity

https://learn.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/how-to-manage-ua-identity-arm

This is directly related to today's practical task.

It explains how to:

- Create a user-assigned identity.
- View its details.
- Assign it to an Azure resource.
- Grant it access through role assignments.
- Manage its lifecycle.

## 5. Role-based access control (RBAC)

### What is Azure RBAC?

https://learn.microsoft.com/en-us/azure/role-based-access-control/overview

I used this to understand how Azure decides what an identity can do.

The main built-in roles worth knowing are:

| Role                      | Purpose                                  |
| ------------------------- | ---------------------------------------- |
| Owner                     | Full access, including managing access   |
| Contributor               | Manage resources but cannot grant access |
| Reader                    | View resources without modifying them    |
| User Access Administrator | Manage access to Azure resources         |

### Troubleshoot Azure RBAC

https://learn.microsoft.com/en-us/azure/role-based-access-control/troubleshooting

Useful for understanding why a user might not be able to access a resource even after being added to a group.

## 6. Practical exercises

### Lab 01 – Manage Microsoft Entra ID Identities

I kept this lab as the main practical exercise for the day.

https://learn.microsoft.com/en-us/training/modules/create-configure-manage-identities/

Things to practise:

- Create a test user.
- Create a security group.
- Add the test user to the group.
- Review group membership.
- Create a user-assigned managed identity.
- Check the identity's details.
- Understand how permissions are assigned.

### Additional practice

Microsoft Entra admin centre:

https://entra.microsoft.com/

Azure Portal:

https://portal.azure.com/

These are the places to explore user management, group membership, enterprise applications and managed identities when authorised access is available.

## 7. Troubleshooting scenario

**Scenario:** A test user is unable to access an Azure resource.

Things to investigate:

1. Check whether the user exists in Microsoft Entra ID.
2. Check whether the user belongs to the expected security group.
3. Check whether the group or user has the required Azure RBAC role.
4. Check the scope of the role assignment.
5. Check whether the assignment is inherited or directly assigned.
6. Verify whether the access change has taken effect.

The aim is to identify the missing group membership or role assignment instead of giving the user unnecessary permissions.

## 8. Practical work checklist

- [ ] Review Microsoft Entra ID users and groups.
- [ ] Create a test user.
- [ ] Create a security group.
- [ ] Add the user to the group.
- [ ] Create a user-assigned managed identity.
- [ ] Review the identity details.
- [ ] Explore Azure role assignments.
- [ ] Troubleshoot the test user's access.
- [ ] Capture screenshots of the completed exercises.

**Access note:** The portal-based exercises and identity creation require an authorised company tenant and appropriate permissions. They should remain pending until access is available.
