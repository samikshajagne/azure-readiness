
# Day 3 – Governance and Cost Management

**Date:** 4 December 2026
**Sprint:** 1
**Topic:** Azure Governance, RBAC, Policy and Cost Management

Today I focused on how an Azure environment is governed. I wanted to understand how organisations control who can access resources, prevent unwanted configurations and keep track of cloud spending.

## 1. YouTube videos

### 1. Azure Governance Explained: Management Groups, Policies, RBAC and Landing Zones

https://www.youtube.com/watch?v=1I40-HIq7Qs

This video covers the overall governance structure in Azure.

Topics covered:

- Management groups and subscriptions.
- Resource groups and tagging.
- Azure Policy.
- Role-based access control.
- Resource locks.
- Landing zones.

### 2. Managing, Reporting, and Reducing Your Costs in Azure – Azure Friday

https://www.youtube.com/watch?v=XQTQz-MgEBA

This is from Microsoft's Azure Friday series.

I referred to it for understanding:

- What contributes to Azure costs.
- Monitoring cloud spending.
- Analysing cost reports.
- Finding opportunities to reduce costs.
- Microsoft Cost Management.

### 3. How to Configure Azure Budgets and Cost Alerts

https://www.youtube.com/watch?v=btDnN9H8cEQ

A practical walkthrough of:

- Creating a subscription budget.
- Configuring spending thresholds.
- Setting up email alerts.
- Monitoring spending against a budget.

## 2. Microsoft Learn resources

### Manage identities and governance in Azure – AZ-104

https://learn.microsoft.com/en-us/training/paths/az-104-manage-identities-governance/

This learning path brings together several topics from today's session, including subscriptions, RBAC, Azure Policy and governance.

### Azure RBAC

https://learn.microsoft.com/en-us/azure/role-based-access-control/overview

I used this to understand how permissions are assigned to users, groups and identities.

Things to focus on:

- Security principal.
- Role definition.
- Scope.
- Role assignment.
- Built-in roles such as Owner, Contributor and Reader.

### Manage subscriptions and RBAC

https://learn.microsoft.com/en-us/training/modules/manage-subscription-access-azure-rbac/

This module includes exercises for viewing and granting access using Azure RBAC and checking activity logs for role changes.

### Azure Policy

https://learn.microsoft.com/en-us/azure/governance/policy/overview

Useful for understanding how organisations enforce rules across Azure resources.

Topics:

- Policy definitions.
- Policy assignments.
- Initiatives.
- Compliance status.
- Effects such as Audit, Deny and Modify.

### Enforce governance with Azure Policy and Resource Locks

https://learn.microsoft.com/en-us/training/modules/enforce-governance-azure-policy-resource-locks/

This module covers assigning built-in policies, creating custom policy definitions and applying resource locks.

### Resource locks

https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources

I used this to understand the difference between:

- CanNotDelete – prevents accidental deletion.
- ReadOnly – prevents modification and deletion through the management plane.

### Azure resource tags

https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources

This explains how tags can be used to organise resources and track ownership, environment and cost-related information.

## 3. Cost Management and budgets

### Microsoft Cost Management

https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/overview-cost-management

This is the main reference for analysing Azure usage and spending.

### Analyse costs and create budgets

https://learn.microsoft.com/en-us/training/modules/analyze-costs-create-budgets-azure-cost-management/

The module covers:

- Understanding how Azure costs accumulate.
- Using Cost Analysis.
- Identifying expensive resources.
- Creating budgets.
- Configuring spending alerts.

### Create and manage budgets

https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets

This is the practical walkthrough for creating a budget at a subscription or supported resource scope.

One important thing I noted: a budget alert is for monitoring and notification. Reaching a budget threshold does not automatically stop the resources or prevent further spending.

## 4. Practical exercises

The following exercises are related to the two labs in the training plan.

### Lab 02a – Manage Subscriptions and RBAC

Things to practise:

- Review the available subscriptions.
- Check subscription properties.
- View existing role assignments.
- Assign a role to a test user or group.
- Compare permissions at subscription and resource-group scope.
- Verify access through RBAC.

### Lab 02b – Manage Governance via Azure Policy

Things to practise:

- Explore built-in policy definitions.
- Assign a policy to a resource group.
- Check compliance status.
- Understand the Deny effect.
- Investigate a deployment blocked by a policy.
- Correct the deployment configuration without weakening the policy.

### Budget exercise

- Open Cost Management.
- Review Cost Analysis.
- Create a monthly budget.
- Configure actual and forecasted cost alerts where supported.
- Review the budget's notification settings.

## 5. Scenario to investigate

**Scenario:** A resource deployment is denied.

Instead of immediately changing permissions or removing the policy, I would check:

1. The deployment error message.
2. The policy assignment applied to the resource or its parent scope.
3. The policy definition and its parameters.
4. Which property of the deployment violates the policy.
5. Whether the deployment can be corrected to meet the existing requirement.

The idea is to fix the deployment configuration rather than bypassing governance controls.

## 6. Additional references

- [Azure governance documentation](https://learn.microsoft.com/en-us/azure/governance/)
- [Azure Policy built-in definitions](https://learn.microsoft.com/en-us/azure/governance/policy/samples/built-in-policies)
- [Azure Cost Management best practices](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/cost-mgt-best-practices)
- [Azure CLI – Role assignments](https://learn.microsoft.com/en-us/cli/azure/role/assignment)
- [Azure CLI – Policy](https://learn.microsoft.com/en-us/cli/azure/policy)

**Access note:** The portal-based labs, policy assignments, role changes and budget creation require an authorised Azure subscription and appropriate permissions. These exercises are pending until access is available.
