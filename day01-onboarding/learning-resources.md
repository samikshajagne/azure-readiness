
# Day 1 – Learning Resources

**Topic:** Azure onboarding and architecture
**Date:** 2 December 2026

I used a mix of Microsoft Learn documentation and YouTube videos to understand how Azure is structured. I also collected a few resources that I can use later for hands-on practice.

## YouTube videos

These helped me understand the concepts with examples instead of just reading documentation.

1. [Azure architecture and networking – AZ-900 (Microsoft Learn)](https://www.youtube.com/watch?v=OWmC6K1O6lo)

   - Covers Azure regions, availability zones, subscriptions, resource groups and management groups.
   - Also includes demonstrations of the Azure portal and Cloud Shell.
2. [Azure Regions, Availability Zones, Resource Groups and Subscriptions – VJ Tech Talks](https://www.youtube.com/watch?v=0ADomQqkaNA)

   - A simpler explanation of the Azure resource hierarchy.
   - Useful for revising the difference between regions, zones, subscriptions and resource groups.

## Microsoft Learn

These are the main documentation pages I referred to during the session.

| Resource                                                                                                                                    | What I used it for                                                           |
| ------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| [Azure architecture components](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/)         | Understanding regions, availability zones, subscriptions and resource groups |
| [Azure Resource Manager](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)                                 | Understanding how Azure resources are managed                                |
| [Management groups](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview)                                           | Understanding how multiple subscriptions can be organised                    |
| [Azure regions](https://learn.microsoft.com/en-us/azure/reliability/regions-overview)                                                        | Learning about Azure's geographical infrastructure                           |
| [Azure CLI documentation](https://learn.microsoft.com/en-us/cli/azure/)                                                                      | Checking CLI commands and their usage                                        |
| [Azure Cloud Shell](https://learn.microsoft.com/en-us/azure/cloud-shell/overview)                                                            | Understanding how to use a browser-based command-line environment            |
| [Create and manage resource groups](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/manage-resource-groups-portal) | Learning how resource groups are created and managed                         |

## Practice and reference resources

I also went through these resources to understand how the concepts are used in actual Azure environments.

### 1. Azure CLI

https://learn.microsoft.com/en-us/cli/azure/

Useful for checking command syntax before running Azure operations.

Commands I wanted to get familiar with:

- `az login`
- `az account show`
- `az account list`
- `az group list`
- `az group create`
- `az group update`

### 2. Guided project – Azure CLI and Cloud Shell

https://learn.microsoft.com/en-us/training/modules/guided-project-manage-resources-cloud-shell-cli/

This is one of the more useful practice resources for this topic. It covers:

- Opening Cloud Shell.
- Creating and listing Azure resources.
- Adding tags.
- Querying resources.
- Cleaning up resources after practice.

The practical exercises will need an authorised Azure environment.

### 3. Azure Resource Manager exercises

https://learn.microsoft.com/en-us/training/modules/use-azure-resource-manager/

This covers resource groups, tags, policies, RBAC and resource locks. Some exercises require access to an Azure subscription, so I have kept this for further practice.

### 4. Azure architecture reference

https://learn.microsoft.com/en-us/azure/architecture/

Useful for looking at how Azure services are combined when designing real applications.

## What I plan to practise when access is available

- Sign in using the company Azure account.
- Check the active tenant and subscription.
- Create a resource group.
- Add owner and purpose tags.
- List resource groups using Azure CLI.
- Explore the Activity Log.
- Understand how resources can be moved between resource groups.

**Note:** The practical tasks above are planned exercises, not completed deployments. I am waiting for the required subscription access.
