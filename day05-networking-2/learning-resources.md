
# Day 5 – Azure Networking 2

**Date:** 7 December 2026
**Sprint:** 1
**Topic:** DNS, Load Balancer, Application Gateway, Bastion and Private Endpoints

Today I continued with Azure networking, focusing more on how applications receive traffic and how private resources can be accessed securely.

## 1. YouTube videos

### 1. Azure Load Balancer Explained

https://www.youtube.com/results?search_query=Microsoft+Azure+Load+Balancer+Microsoft+Learn

I used this search to find Microsoft's explanations and demonstrations of Azure Load Balancer.

Topics to focus on:

- Public and internal load balancers.
- Frontend and backend pools.
- Health probes.
- Load-balancing rules.
- Backend health monitoring.

### 2. Azure Application Gateway

https://www.youtube.com/results?search_query=Microsoft+Azure+Application+Gateway+Microsoft+Reactor

Useful for understanding:

- Layer 7 load balancing.
- HTTP and HTTPS traffic.
- URL-based routing.
- Backend pools.
- TLS termination.
- Web Application Firewall.

### 3. Azure Bastion – Secure VM Access

https://www.youtube.com/results?search_query=Microsoft+Azure+Bastion+VM+without+public+IP

I wanted to understand how administrators can connect to Azure virtual machines without exposing their public IP addresses.

### 4. Azure Private Endpoints Explained

https://www.youtube.com/results?search_query=Microsoft+Azure+Private+Endpoint+Private+Link+explained

Useful for understanding private connectivity to Azure services and how private IP addresses are used.

**Note:** The links above are YouTube search pages for the respective topics, rather than individual video links.

## 2. Microsoft Learn resources

### AZ-104 – Manage Virtual Networks

https://learn.microsoft.com/en-us/training/paths/az-104-manage-virtual-networks/

I kept this learning path for revising the networking concepts from the previous session and moving into DNS, connectivity and traffic management.

### Azure DNS

https://learn.microsoft.com/en-us/azure/dns/dns-overview

Covers:

- Public DNS zones.
- Private DNS zones.
- DNS records.
- Name resolution.
- DNS hosting in Azure.

### Azure Load Balancer

https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview

I used this to understand how Azure distributes incoming network traffic across multiple backend resources.

Important concepts:

- Frontend IP configuration.
- Backend pools.
- Health probes.
- Load-balancing rules.
- Inbound and outbound connectivity.

### Introduction to Azure Load Balancer

https://learn.microsoft.com/en-us/training/modules/intro-to-azure-load-balancer/

Useful for understanding when to choose an Azure Load Balancer and how it works.

### Azure Application Gateway

https://learn.microsoft.com/en-us/azure/application-gateway/overview

Covers:

- Layer 7 load balancing.
- HTTP and HTTPS listeners.
- Backend pools.
- Routing rules.
- Path-based routing.
- TLS termination.
- Web Application Firewall.

### Introduction to Azure Application Gateway

https://learn.microsoft.com/en-us/training/modules/intro-to-azure-application-gateway/

A useful introduction to Application Gateway and its role in managing web traffic.

### Azure Bastion

https://learn.microsoft.com/en-us/azure/bastion/bastion-overview

This explains how Bastion provides secure RDP and SSH access to virtual machines through their private IP addresses.

One important point: the target VM does not need its own public IP address when accessed through Bastion.

### Deploy Azure Bastion

https://learn.microsoft.com/en-us/azure/bastion/quickstart-host-portal

A practical walkthrough for deploying Bastion through the Azure Portal.

### Private Endpoints

https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview

I used this to understand how an Azure service can be accessed through a private IP address in a virtual network.

Topics:

- Azure Private Link.
- Private endpoint network interfaces.
- Private DNS integration.
- Private connectivity to PaaS services.

## 3. Practical lab

### Lab 06 – Implement Network Traffic Management

https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_06-Implement_Network_Traffic_Management.html

This is the main lab for today's session.

It covers both Azure Load Balancer and Application Gateway.

Things to practise:

**Azure Load Balancer**

- Create a frontend IP configuration.
- Configure a backend pool.
- Add a health probe.
- Create a load-balancing rule.
- Check backend health.
- Test traffic distribution.

**Application Gateway**

- Create an Application Gateway.
- Configure frontend and backend settings.
- Add HTTP listeners.
- Configure routing rules.
- Explore path-based routing.
- Check backend health.

The lab requires an Azure subscription.

## 4. Troubleshooting resources

### Troubleshoot Azure Load Balancer

https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-troubleshoot

Useful when a backend VM is showing as unhealthy or incoming connections are failing.

Things to check:

- Health probe configuration.
- Backend pool membership.
- NSG rules.
- VM service status.
- Load-balancing rules.
- Backend health status.

### Azure Network Watcher

https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-overview

I kept this as a reference for investigating connectivity problems and checking whether network traffic is reaching the expected destination.

## 5. Practical checklist

### DNS and traffic management

- [ ] Understand public and private DNS zones.
- [ ] Explore DNS records and name resolution.
- [ ] Create an Azure Load Balancer.
- [ ] Configure a backend pool.
- [ ] Configure a health probe.
- [ ] Test backend health.
- [ ] Explore Application Gateway listeners and routing rules.

### Secure access

- [ ] Deploy Azure Bastion.
- [ ] Connect to a VM using its private IP.
- [ ] Verify that the VM does not need a public IP.
- [ ] Understand private endpoints.
- [ ] Explore private DNS integration.

### Troubleshooting

- [ ] Investigate an unhealthy load-balancer backend.
- [ ] Check the health probe and backend configuration.
- [ ] Review the relevant NSG rules.
- [ ] Verify that the application is listening on the expected port.
- [ ] Test connectivity after correcting the issue.

**Access note:** Azure deployment and troubleshooting exercises require subscription access. The documentation can be studied independently, but the cloud exercises are pending until access is available.
