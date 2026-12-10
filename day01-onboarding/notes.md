
# Day 1 – Azure Onboarding and Structure

**Date:** 2 December 2026
**Duration:** 4 hours
**Area:** Azure Fundamentals

## What I covered today

I started with the basics of Azure and how resources are organised. Before working with individual services, I wanted to understand the overall structure and how an organisation manages its Azure environment.

I went through tenants, management groups, subscriptions, resource groups and resources. The hierarchy was an important part of today's learning.

One thing I understood is that these components serve different purposes. A subscription is used for billing and resource management, while resource groups help organise related resources. Management groups are useful when an organisation has multiple subscriptions and wants to apply common governance rules.

## Regions and availability zones

I also studied Azure regions and availability zones.

A region is a geographical area where Microsoft operates Azure datacenters. Availability zones are separate physical locations within a supported region.

This is important when deploying applications that need to remain available even if one datacenter location has an issue.

I also learned that not every Azure service is available in every region, so region selection needs to be checked before deployment.

## Tools explored

I looked into the different ways Azure can be managed:

- **Azure Portal:** Graphical interface for creating and managing resources.
- **Azure CLI:** Command-line tool for managing Azure.
- **Cloud Shell:** Browser-based environment where Azure CLI and PowerShell can be used.
- **VS Code:** Editor that can be used for Azure development and infrastructure files.
- **Bicep extension:** Helps write and work with Bicep files for Azure infrastructure deployments.

I also noted some basic Azure CLI commands for checking the account and listing resources.

```bash
az login
az account show
az account list --output table
az group list --output table
```

I have kept these commands for reference and still need to test them in the company environment.

## Activity Log and resource tags

I went through the purpose of Azure Activity Log and resource tags.

The Activity Log is useful when investigating changes made to Azure resources. It can help identify the operation, its status and the user or identity associated with it.

Tags are key-value pairs used to organise and identify resources. For example, an organisation can use tags such as owner, environment and purpose to make resource management easier.

## Practical work planned

The day's practical activities included:

- Completing the baseline knowledge assessment.
- Setting up Azure CLI.
- Checking the Azure account details.
- Creating a resource group.
- Adding owner and purpose tags.
- Exploring the Activity Log.
- Understanding how resources can be moved between resource groups.

## Blocker

I did not have access to the company Azure subscription during this session. Because of that, I could study the commands and understand the steps, but could not create resources or capture actual Azure portal screenshots.

The practical exercises are still pending until access is provided.

## Questions to revisit

1. What is the difference between an Azure tenant and an Azure subscription in an actual company setup?
2. Can resources inside the same resource group belong to different regions?
3. What happens to the resources when a resource group is deleted?
4. How can Activity Log information help when investigating an unexpected resource change?

## My understanding

Today gave me a clearer picture of how Azure is organised and how its management tools fit together. I have a basic understanding of the hierarchy now. The next step is to work with these components directly once subscription access is available.
