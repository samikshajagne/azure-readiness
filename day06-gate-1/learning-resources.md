
# Day 6 – Gate 1: Sprint 1 Review

**Date:** 8 December 2026
**Sprint:** 1
**Topic:** Azure Foundations, Identity, Governance and Networking

Today was meant to be a review and assessment day. I used the previous five days' material to revise the concepts and prepare for the practical landing-zone assessment.

## 1. Revision resources

I went back through the resources from the previous sessions instead of starting a new topic.

### Day 1 – Azure structure and fundamentals

- [Azure fundamental concepts](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/considerations/fundamental-concepts)
- [Azure resource manager overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)

Revision points:

- Tenant, management groups and subscriptions.
- Resource groups and Azure resources.
- Regions and availability zones.
- Azure Portal, CLI and Cloud Shell.
- Resource tags and Activity Log.

### Day 2 – Identity and access

- [Microsoft Entra ID documentation](https://learn.microsoft.com/en-us/entra/identity/)
- [Managed identities for Azure resources](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview)
- [Azure RBAC overview](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)

Revision points:

- Users and groups.
- Service principals.
- System-assigned and user-assigned managed identities.
- Role assignments and scopes.
- Troubleshooting missing permissions.

### Day 3 – Governance and cost

- [Azure Policy overview](https://learn.microsoft.com/en-us/azure/governance/policy/overview)
- [Resource locks](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)
- [Azure Cost Management](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/overview-cost-management)

Revision points:

- RBAC versus Azure Policy.
- Policy assignments and compliance.
- Delete and read-only locks.
- Resource tags.
- Budgets and cost alerts.

### Day 4 – Networking 1

- [Azure Virtual Network documentation](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview)
- [VNet peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview)
- [Network security groups](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
- [Network Watcher](https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-overview)

Revision points:

- VNets and subnets.
- NSGs and application security groups.
- VNet peering.
- Route tables.
- Network connectivity troubleshooting.

### Day 5 – Networking 2

- [Azure DNS](https://learn.microsoft.com/en-us/azure/dns/dns-overview)
- [Azure Load Balancer](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview)
- [Application Gateway](https://learn.microsoft.com/en-us/azure/application-gateway/overview)
- [Azure Bastion](https://learn.microsoft.com/en-us/azure/bastion/bastion-overview)
- [Private Endpoints](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview)

Revision points:

- Public and private DNS.
- Load-balancer frontend and backend pools.
- Health probes and load-balancing rules.
- Layer 4 versus Layer 7 traffic management.
- Secure VM access through Bastion.
- Private connectivity through Private Endpoints.

## 2. Practical assessment – Governed landing zone

The planned practical assessment was to build a small, governed Azure environment using a written brief.

**Time allowed:** 150 minutes

The following was the assessment checklist I used to understand what the environment needed.

### Part A – Resource organisation

- Create a resource group.
- Apply suitable tags for owner, purpose and environment.
- Check the subscription and resource-group details.
- Review the available resource inventory.

### Part B – Identity and access

- Identify the users and groups that need access.
- Assign suitable RBAC roles.
- Use the narrowest practical scope.
- Check whether a user has the required permissions.
- Understand where a managed identity would be appropriate.

### Part C – Governance

- Review the required Azure Policy settings.
- Check policy assignments and compliance.
- Apply an appropriate resource lock.
- Review the resource tags.
- Configure a budget and alert threshold.

### Part D – Networking

- Plan the VNet address space.
- Divide the network into suitable subnets.
- Configure NSG rules.
- Review the required connectivity.
- Check whether private access is needed for any services.

### Part E – Verification

- Review resource configuration.
- Check role assignments.
- Review policy compliance.
- Verify network settings.
- Export the resource list for review.

## 3. Azure CLI reference

These commands were useful for understanding how to inspect the environment.

Check the current account:

```bash
az account show
```

List subscriptions:

```bash
az account list --output table
```

List resource groups:

```bash
az group list --output table
```

List resources inside a resource group:

```bash
az resource list --resource-group <resource-group-name> --output table
```

Export the resource inventory as JSON:

```bash
az resource list --resource-group <resource-group-name> --output json > resource-inventory.json
```

List role assignments:

```bash
az role assignment list --all --output table
```

These are inspection commands. They do not create the landing zone or replace the required configuration and verification work.

## 4. Sprint 1 self-assessment quiz

I used these 25 questions to check my understanding. I attempted them without looking at the answers first.

1. What is the difference between a Microsoft Entra tenant and an Azure subscription?
2. What is the purpose of a resource group?
3. What is the difference between a region and an availability zone?
4. What is the difference between a user and a service principal?
5. How does a managed identity help an Azure application?
6. What is the difference between system-assigned and user-assigned managed identities?
7. What are the three main elements of an RBAC role assignment?
8. What is the difference between assigning a role at subscription scope and resource-group scope?
9. What is Azure Policy used for?
10. How is Azure Policy different from Azure RBAC?
11. What is the difference between a Delete lock and a Read-only lock?
12. Does an Azure budget automatically stop resources when its limit is reached?
13. Why are resource tags useful?
14. What is a VNet?
15. Why do we divide a VNet into subnets?
16. What is the purpose of an NSG?
17. What is the difference between an NSG and a route table?
18. What is VNet peering?
19. Is VNet peering transitive by default?
20. What is the purpose of Network Watcher?
21. What is the difference between Azure Load Balancer and Application Gateway?
22. What does a health probe check?
23. How does Azure Bastion provide access to a VM without its own public IP?
24. What is a Private Endpoint?
25. Why is private DNS configuration important when using Private Endpoints?

## 5. Answer key

<details>
<summary>Show answers after attempting the quiz</summary>

1. A tenant is the Microsoft Entra identity boundary; a subscription is an Azure resource-management and billing boundary.
2. It is a logical container for Azure resources.
3. A region is a geographical Azure location; availability zones are physically separate locations within a supported region.
4. A user represents a person; a service principal represents an application or workload identity in a tenant.
5. It allows an Azure workload to authenticate without storing credentials in application code.
6. A system-assigned identity is tied to one resource's lifecycle; a user-assigned identity is a separate resource that can be shared.
7. Security principal, role definition and scope.
8. Subscription scope applies across that subscription; resource-group scope is limited to that resource group and its resources.
9. It enforces or audits rules about resource configuration.
10. RBAC controls who can perform actions; Policy controls whether resource configurations meet defined rules.
11. Delete prevents deletion; Read-only prevents modification and deletion.
12. No. Budgets generate alerts or trigger configured actions; they do not automatically stop spending.
13. Tags help organise, identify and report on resources.
14. A logically isolated network in Azure.
15. Subnets divide address space and help organise and isolate workloads.
16. It filters network traffic using inbound and outbound security rules.
17. An NSG filters traffic; a route table determines where network traffic is directed.
18. It connects two Azure virtual networks privately.
19. No. Peering is non-transitive by default.
20. It helps monitor and troubleshoot network connectivity.
21. Load Balancer operates at Layer 4; Application Gateway provides Layer 7 web traffic routing.
22. It checks whether a backend instance is healthy and able to receive traffic.
23. Bastion provides secure RDP/SSH connectivity through the Azure virtual network.
24. A network interface with a private IP address that provides private connectivity to a supported service.
25. DNS needs to resolve the service name to the private endpoint's IP address for the intended private connection.

</details>

## 6. Practical work and evidence

The original assessment required a governed landing zone to be built and a resource inventory to be exported.

Since subscription access was unavailable, I could revise the configuration steps and attempt the quiz, but I could not honestly record a successful Azure deployment or resource export.

Evidence to collect once access is available:

- Resource group and tags.
- Role assignments.
- Policy assignment and compliance.
- Budget configuration.
- VNet and subnet configuration.
- NSG rules.
- Resource inventory export.
- Assessment score.

**Main reference:** [Microsoft AZ-104 learning paths](https://learn.microsoft.com/en-us/credentials/certifications/azure-administrator/)
