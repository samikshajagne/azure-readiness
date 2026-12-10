
# Day 3 – Governance and Cost Management

**Date:** 4 December 2026
**Sprint:** 1
**Duration:** 4 hours
**Topic:** Azure Governance and Cost Management

## What I studied

Today I focused on how Azure resources are governed once an organisation starts using multiple subscriptions and services.

I went through RBAC, Azure Policy, resource locks, tags and Cost Management. Earlier I had studied users and groups in Microsoft Entra ID. Today I looked at how those identities are given permissions to actually work with Azure resources.

## RBAC and role assignments

I revised Azure Role-Based Access Control and how permissions are assigned.

A role assignment basically connects three things:

- Who needs access (user, group or service principal).
- What permissions they need (role).
- Where those permissions apply (scope).

I went through the common roles:

| Role                      | What it allows                           |
| ------------------------- | ---------------------------------------- |
| Owner                     | Manage resources and grant access        |
| Contributor               | Manage resources but cannot grant access |
| Reader                    | View resources without modifying them    |
| User Access Administrator | Manage access to Azure resources         |

I also understood why scope is important. A user might have access to one resource group without having permissions across the entire subscription.

## Azure Policy

Next, I studied Azure Policy and how it is used to enforce organisational rules.

For example, an organisation might want all resources to be deployed only in approved regions. Instead of depending on every developer to remember this requirement, a policy can be assigned to enforce it.

I noted a few important terms:

- Policy definition – describes the rule.
- Policy assignment – applies the rule at a particular scope.
- Initiative – groups multiple policy definitions.
- Compliance – shows whether resources meet the assigned requirements.

I also looked at different policy effects.

The Deny effect was particularly relevant to today's troubleshooting exercise. If a deployment violates a policy with a Deny effect, Azure blocks the deployment.

## Resource locks and tags

I also covered resource locks.

There are two main types I focused on:

- **CanNotDelete:** Prevents a resource from being deleted.
- **ReadOnly:** Prevents changes and deletion through the management plane.

These are useful for protecting important resources from accidental changes.

Tags were another topic. They are key-value pairs that help identify resources based on ownership, environment, department or purpose.

For example:

| Key         | Value       |
| ----------- | ----------- |
| owner       | Engineering |
| environment | Production  |
| department  | IT          |
| purpose     | Backend API |

Tags can also help when analysing resource costs. However, they do not automatically act as access controls or get inherited by every resource.

## Cost Management and budgets

I went through Microsoft Cost Management and how organisations monitor their cloud spending.

Cost Analysis helps identify where money is being spent and which services or resources contribute most to the bill.

I also studied budgets and alerts.

A budget can be configured for a particular scope and period. Alerts can notify people when actual or forecasted spending reaches specified thresholds.

One important point I noted is that creating a budget does not automatically stop resources when the budget is exceeded. It is mainly used for monitoring and notifying the relevant people.

## Deployment denied – troubleshooting scenario

The practical scenario for today was a deployment being denied because of an Azure Policy.

My approach would be to check the deployment error first, identify the policy assignment responsible and understand which requirement was violated.

For example, if a policy allows deployments only in Central India and the deployment is configured for another region, the correct fix would be to change the deployment region if that meets the application requirements.

Removing the policy just to make the deployment succeed would not be the right approach.

## Practical work

The planned exercises included:

- Reviewing subscriptions and role assignments.
- Managing access using RBAC.
- Exploring Azure Policy definitions.
- Assigning a policy.
- Checking compliance.
- Investigating a denied deployment.
- Creating a budget with alerts.

**Blocker:** I did not have access to the company Azure subscription, so I could not perform the actual role assignments, policy deployments or budget configuration. I studied the concepts and documented the steps for when access becomes available.

## Things I want to understand better

1. If a user has Contributor access, why can't they assign roles to other users?
2. What happens when multiple Azure Policies apply to the same resource?
3. How can I identify the exact policy responsible for a denied deployment?
4. Can a resource have both a ReadOnly and CanNotDelete lock?
5. How are costs attributed when resources do not have tags?

## My understanding

Today helped me understand that managing Azure is not just about creating resources. There also needs to be control over who can access them, what configurations are allowed and how much the environment is costing.

The most important distinction for me was between RBAC and Azure Policy. RBAC controls who can perform an action, while Azure Policy controls whether a resource configuration meets the organisation's requirements.

I still need to work through both labs in an actual Azure environment to get comfortable with the portal and troubleshooting process.
