
# Day 4 – Networking 1

**Date:** 5 December 2026
**Sprint:** 1
**Duration:** 4 hours
**Topic:** Azure Virtual Networking

## What I studied

Today I focused on how Azure resources communicate with each other over virtual networks.

I started with Azure Virtual Networks (VNets). A VNet provides an isolated private network for Azure resources. It has its own address space, which can be divided into smaller subnets.

I understood that resources in the same VNet can communicate by default, subject to the network security rules and other configurations. Resources in different VNets need an explicit connectivity setup, such as VNet peering.

## VNets and subnets

I went through how IP address ranges are assigned to VNets and divided into subnets.

For example, a company might keep its web servers and backend services in separate subnets instead of putting everything in one network.

This makes it easier to organise resources and apply different security rules depending on the workload.

I also revised private and public IP addresses and why choosing non-overlapping address spaces is important when connecting different networks.

## Network Security Groups

Next, I studied Network Security Groups (NSGs).

An NSG contains security rules that allow or deny inbound and outbound network traffic based on details such as source, destination, port and protocol.

For example, a web server might need to accept HTTP or HTTPS traffic, while database access should be restricted to the application subnet.

I also looked at rule priorities. When multiple rules apply, Azure evaluates them based on priority, with lower numbers evaluated first.

## Application Security Groups

I also went through Application Security Groups (ASGs).

Instead of writing security rules around individual VM IP addresses, ASGs allow network interfaces to be grouped based on their application role.

For example, web servers can belong to one ASG and backend servers to another. NSG rules can then refer to these groups.

This seems easier to maintain when the number of VMs increases or their IP addresses change.

## VNet peering

I studied VNet peering and how it connects two Azure virtual networks.

Peering allows resources in connected VNets to communicate using private IP addresses over Microsoft's backbone network.

I noted that:

- The address spaces of the two VNets should not overlap.
- Peering needs to be configured on both sides.
- The peering connection should show as Connected.
- Peering is not automatically transitive.

The last point is important. If VNet A is peered with VNet B, and VNet B is peered with VNet C, that does not automatically mean A can communicate with C.

## Routing

I also covered how Azure decides where network traffic should go.

Azure uses system routes by default. Custom routes, also called user-defined routes, can be added when traffic needs to follow a specific path.

For example, an organisation might want traffic from a subnet to pass through a network virtual appliance or firewall before reaching another network.

## Network troubleshooting

The practical scenario for today involved two virtual machines that could not communicate.

I looked into how Network Watcher can help investigate this kind of issue.

Some of the tools I noted were:

- IP flow verify – checks whether traffic is allowed or denied by an NSG.
- Next hop – identifies the next destination for network traffic.
- Connection troubleshoot – helps investigate connectivity between endpoints.
- Effective security rules – shows which NSG rules apply to a network interface.

The idea is to identify the actual point where traffic is blocked instead of randomly changing security rules.

## Practical work

The planned exercises included:

- Creating VNets and subnets.
- Configuring NSGs and security rules.
- Exploring application security groups.
- Connecting two VNets using peering.
- Creating and checking custom routes.
- Testing connectivity between virtual machines.
- Troubleshooting blocked connections using Network Watcher.

**Blocker:** I did not have access to the company Azure subscription, so I could not create the networks or run the connectivity tests. I studied the configurations and documented the troubleshooting steps for later practice.

## Things I want to understand better

1. What happens if two VNets have overlapping IP address ranges?
2. Why is VNet peering not transitive by default?
3. When should I use an ASG instead of directly specifying IP addresses in an NSG rule?
4. How does Azure decide between a system route and a user-defined route?
5. How can Network Watcher identify the exact NSG rule blocking a connection?

## My understanding

Today helped me understand that networking is not just about connecting two machines. The network also needs proper segmentation, security rules and routing.

I found NSGs and VNet peering particularly important because they are directly related to controlling communication between application components.

I still need to configure two VNets and troubleshoot an actual connection to become comfortable with these concepts.
