
# Day 2 – Identity

**Date:** 3 December 2026
**Duration:** 4 hours
**Sprint:** 1
**Topic:** Microsoft Entra ID and Identity Management

## What I studied

Today I focused on identity management in Azure and how access is controlled for users, applications and other services.

I started with Microsoft Entra ID, which is Microsoft's cloud-based identity and access management service. It is used to manage identities and control how they authenticate and access applications and resources.

I went through the different types of identities and understood that not every identity in an Azure environment represents a person. Applications and Azure resources also need identities to access other services.

## Users and groups

I studied how users and groups are organised in Microsoft Entra ID.

Users represent individual identities, while groups make it easier to manage access for multiple users together.

For example, instead of assigning the same permissions individually to ten employees, an administrator can create a group, add those employees and assign the required access to the group.

This makes access management easier, especially when people join or leave a team.

## Service principals

I also looked into service principals and how applications authenticate with Microsoft Entra ID.

A service principal represents an application's identity in a particular tenant. It can be given permissions to access resources or APIs.

I found this useful because backend applications and automation jobs often need their own identity instead of depending on someone's personal login.

## Managed identities

One of the important topics today was managed identities.

Managed identities allow Azure resources to authenticate to other supported Azure services without requiring credentials to be stored directly in application code.

I studied the two types:

**System-assigned managed identity**

- Created as part of an Azure resource.
- Its lifecycle is connected to that resource.
- It is removed when the associated resource is deleted.

**User-assigned managed identity**

- Created as a separate Azure resource.
- Has an independent lifecycle.
- Can be assigned to multiple supported Azure resources.

The practical exercise specifically required creating a user-assigned managed identity, so I spent time understanding how it is created and how permissions can be granted to it.

## Role assignments and access control

I also revised Azure RBAC and its role assignments.

The three main roles I focused on were:

- Owner – can manage resources and access.
- Contributor – can manage resources but cannot grant access.
- Reader – can view resources but cannot make changes.

I understood that assigning a role is not just about choosing the right permission. The scope also matters. A role can be assigned at different levels, such as a subscription, resource group or individual resource.

## Access troubleshooting scenario

The scenario for today was that a test user could not access a resource.

I noted the checks that should be performed:

1. Verify that the user exists.
2. Check the user's group membership.
3. Review the role assignments.
4. Confirm that the role is assigned at the correct scope.
5. Check whether the user has the required permissions.

The important part is to find the actual missing permission instead of assigning a broader role just to make access work.

## Practical work

The planned lab included:

- Managing Microsoft Entra ID users.
- Creating and managing groups.
- Adding a user to a group.
- Creating a user-assigned managed identity.
- Reviewing role assignments.
- Troubleshooting a test user's access.

**Blocker:** Azure subscription and tenant access were not available for the practical exercises. I studied the concepts and documented the steps, but could not create the test user, group or managed identity in the company environment.

## Things I want to understand better

1. What is the difference between an application registration and a service principal?
2. Can one user-assigned managed identity be attached to multiple Azure resources?
3. How does Azure decide which role assignment takes priority when a user has multiple roles?
4. How can I check whether access is coming directly from a user assignment or through group membership?

## My understanding

The main thing I understood today is that identity management is not limited to creating user accounts. Applications and Azure resources also need identities, and each identity should only receive the permissions it actually needs.

I want to practise creating a managed identity and testing access once the company Azure environment is available.
