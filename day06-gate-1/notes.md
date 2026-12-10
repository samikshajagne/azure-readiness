
# Day 6 – Gate 1: Sprint 1 Review

**Date:** 8 December 2026
**Sprint:** 1
**Duration:** 4 hours
**Assessment:** Azure foundations, identity, governance and networking

## What I revised

Today was the first review day of the programme. I went back through the topics covered from Day 1 to Day 5 and revised how the different Azure services fit together.

I started with the Azure resource hierarchy, including tenants, management groups, subscriptions and resource groups. I also revised regions, availability zones, resource tags and the basic use of Azure CLI.

After that, I revised Microsoft Entra ID, users, groups, service principals and managed identities. I went through RBAC scopes and how role assignments control access to Azure resources.

The governance revision covered Azure Policy, resource locks, tags, budgets and Cost Management. One distinction I focused on was that RBAC controls access, whereas Azure Policy checks or enforces resource configuration requirements.

## Networking revision

I revised the networking topics from both sessions.

The main concepts covered were:

- VNets and subnets.
- NSGs and application security groups.
- VNet peering and route tables.
- DNS and private DNS zones.
- Azure Load Balancer and health probes.
- Application Gateway and Layer 7 routing.
- Azure Bastion.
- Private Endpoints.

I also went through common connectivity issues, such as an NSG blocking traffic, incorrect routing, an unhealthy backend or an application not listening on the expected port.

## Practical assessment

The planned assessment involved building a governed landing zone within 150 minutes.

The environment was expected to include resource organisation, tags, identity and access assignments, governance policies, network configuration and verification.

The final step was to export the resource inventory for review.

I reviewed the required steps and the Azure CLI commands that could be used to inspect the environment.

## Quiz revision

I prepared a 25-question revision quiz covering the five learning days.

The questions covered Azure structure, Entra ID, managed identities, RBAC, Azure Policy, cost management, VNets, NSGs, peering, DNS, Load Balancer, Application Gateway, Bastion and Private Endpoints.

## Blocker

The company Azure subscription was still unavailable. Because of this, I could not complete the practical landing-zone deployment or generate an actual resource inventory export.

The assessment topics and configuration steps were reviewed, but the cloud deployment evidence remained pending.

## Sprint 1 takeaway

The first sprint helped me understand how Azure resources are organised, how access is controlled, how governance rules are applied and how network connectivity is managed.

I also understood that these services should not be configured independently. Identity, governance and networking all affect how securely an application can run in Azure.

The next step is to apply these concepts in an actual subscription rather than only reviewing the documentation.
