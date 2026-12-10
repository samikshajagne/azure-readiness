
# Day 4 – Azure Networking 1

**Date:** 5 December 2026
**Sprint:** 1
**Topic:** Virtual Networks, Subnets, NSGs and Connectivity

Today I focused on how networking works inside Azure. I wanted to understand how virtual machines and other resources communicate, how network traffic is controlled and what happens when two virtual networks need to connect.

## 1. YouTube videos

### 1. Azure architecture and networking – AZ-900, Video 3

https://www.youtube.com/watch?v=OWmC6K1O6lo

**Channel:** Microsoft Learn

This was useful for revising Azure's networking fundamentals.

Topics covered:

- Virtual networks and subnets.
- Network Security Groups.
- VNet peering.
- VPN gateways and ExpressRoute.
- Azure DNS.
- Basic networking demonstrations.

### 2. Advanced networking concepts in Microsoft Azure

https://www.youtube.com/watch?v=D1ZBTSZH3SE

**Channel:** Microsoft Reactor

This is a more advanced session covering networking in enterprise environments.

Topics I wanted to understand:

- Hub-and-spoke network architecture.
- Private connectivity.
- Network security.
- DNS and hybrid connectivity.
- Network Watcher.
- Azure networking best practices.

### 3. Azure Core IaaS Study Hall – Introduction to Azure Virtual Networks

https://learn.microsoft.com/en-us/shows/learn-live/azure-core-iaas-study-hall-ep20-introduction-to-azure-virtual-networks

This Microsoft Learn session includes demonstrations of:

- Creating virtual networks.
- Public and private IP addresses.
- DNS configuration.
- Global VNet peering.
- Virtual network routing.

## 2. Microsoft Learn resources

### AZ-104 – Configure and manage virtual networks

https://learn.microsoft.com/en-us/training/paths/az-104-manage-virtual-networks/

This is the main learning path I kept for today's networking topics.

It includes modules on:

- Configuring virtual networks.
- Configuring network security groups.
- Hosting domains using Azure DNS.
- Configuring VNet peering.
- Managing network traffic using routes.

### Introduction to Azure Virtual Networks

https://learn.microsoft.com/en-us/training/modules/introduction-to-azure-virtual-networks/

Covers:

- Virtual network basics.
- Public and private IP addressing.
- DNS.
- VNet peering.
- Traffic routing.
- Azure NAT.

### Configure network security groups

https://learn.microsoft.com/en-us/training/modules/secure-and-isolate-with-nsg-and-service-endpoints/

Useful for understanding how NSG rules control inbound and outbound network traffic.

### Configure Application Security Groups

https://learn.microsoft.com/en-us/azure/virtual-network/application-security-groups

This explains how ASGs help group virtual machines based on their application role instead of having to maintain individual IP-based rules.

### Configure VNet peering

https://learn.microsoft.com/en-us/training/modules/configure-vnet-peering/

Covers:

- Why VNet peering is used.
- Connecting virtual networks.
- Gateway transit.
- Hub-and-spoke networking.
- User-defined routes.

## 3. Practical labs

### Lab 04 – Implement Virtual Networking

GitHub lab instructions:

https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_04-Implement_Virtual_Networking.html

This lab is useful for practising:

- Creating a virtual network.
- Configuring subnets.
- Creating and associating NSGs.
- Configuring network rules.
- Testing connectivity between resources.

### Lab 05 – Implement Intersite Connectivity

GitHub lab instructions:

https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_05-Implement_Intersite_Connectivity.html

This lab covers:

- Creating two virtual networks.
- Deploying resources in separate networks.
- Configuring VNet peering.
- Testing communication.
- Creating custom routes.

## 4. Network troubleshooting tools

### Azure Network Watcher

https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-overview

Network Watcher provides tools for monitoring and troubleshooting Azure network connectivity.

The tools I wanted to understand include:

- **IP flow verify:** Checks whether a packet is allowed or denied by an NSG.
- **Next hop:** Shows where traffic is routed next.
- **Connection troubleshoot:** Helps identify connectivity problems between endpoints.
- **Effective security rules:** Shows the security rules applied to a network interface.

### Network Watcher connection troubleshoot

https://learn.microsoft.com/en-us/azure/network-watcher/connection-troubleshoot-overview

Useful for investigating why two resources cannot communicate.

## 5. Local practice and references

I also kept a few resources for practising general networking concepts without an Azure subscription.

### Cisco Packet Tracer

https://www.netacad.com/cisco-packet-tracer

Useful for understanding:

- Network topologies.
- IP addressing.
- Routers and switches.
- Routing.
- Basic connectivity troubleshooting.

### Subnet Calculator

https://www.subnet-calculator.com/

Useful for practising CIDR notation, subnet masks and IP address ranges.

### Microsoft Azure Networking Documentation

https://learn.microsoft.com/en-us/azure/networking/fundamentals/

A central reference for Azure networking services and their use cases.

## 6. Practical checklist

### Virtual network setup

- [ ] Create a VNet with an appropriate address space.
- [ ] Create separate subnets.
- [ ] Understand public and private IP addresses.
- [ ] Create an NSG.
- [ ] Add inbound and outbound rules.
- [ ] Associate the NSG with a subnet or network interface.
- [ ] Explore application security groups.

### Connectivity

- [ ] Create two VNets with non-overlapping address spaces.
- [ ] Configure VNet peering.
- [ ] Check peering status.
- [ ] Test connectivity between resources.
- [ ] Explore route tables and user-defined routes.

### Troubleshooting

- [ ] Investigate a blocked connection.
- [ ] Check effective security rules.
- [ ] Use IP flow verify.
- [ ] Check the next hop.
- [ ] Verify connectivity after correcting the rule.

**Access note:** The Azure labs require an authorised subscription and suitable permissions. The documentation and networking concepts can be studied independently, but Azure resource creation and Network Watcher exercises are pending until access is available.
