
# Day 5 – Networking 2

**Date:** 7 December 2026
**Sprint:** 1
**Duration:** 4 hours
**Topic:** DNS, Load Balancing and Secure Connectivity

## What I studied

Today I continued with Azure networking, but focused more on how traffic reaches applications and how administrators can access resources securely.

I covered DNS, Azure Load Balancer, Application Gateway, Bastion and Private Endpoints.

## DNS in Azure

I started with DNS and how domain names are translated into IP addresses.

I went through Azure DNS and the difference between public and private DNS zones.

A public DNS zone is used to manage DNS records for names that need to be resolved over the public internet. Private DNS zones are used for name resolution within connected virtual networks.

I also looked at how private DNS zones are useful when working with private endpoints.

## Azure Load Balancer

Next, I studied Azure Load Balancer.

It distributes incoming network traffic across multiple backend resources. It operates at Layer 4, which means it works with network information such as IP addresses and TCP or UDP ports.

I noted the main components:

- **Frontend IP:** The address through which clients reach the load balancer.
- **Backend pool:** Contains the resources receiving traffic.
- **Health probe:** Checks whether backend instances are healthy.
- **Load-balancing rule:** Defines how traffic is distributed.

The health probe is particularly important. If a backend fails its health checks, the load balancer can stop sending new traffic to it.

## Application Gateway

I also studied Azure Application Gateway.

Unlike Azure Load Balancer, Application Gateway works at Layer 7 and understands HTTP and HTTPS traffic.

It supports features such as:

- Host-based routing.
- Path-based routing.
- TLS termination.
- Backend health monitoring.
- Web Application Firewall.

For example, requests to `/images` and `/videos` can be directed to different backend pools using path-based routing.

This makes Application Gateway useful for web applications that need more control over incoming HTTP traffic.

## Azure Bastion

Another topic was Azure Bastion.

Bastion provides secure RDP and SSH connectivity to virtual machines through the Azure Portal or supported clients.

The part I found useful was that the target VM does not need a public IP address. The connection is made through the VM's private IP within its virtual network.

This reduces the need to expose management ports such as RDP and SSH directly to the internet.

## Private Endpoints

I also went through Private Endpoints and Azure Private Link.

A private endpoint creates a network interface with a private IP address in a virtual network. It allows a supported Azure service to be accessed through private connectivity.

For example, an application running inside a VNet can access an Azure Storage account through a private endpoint instead of relying on its public endpoint.

I also noted that DNS configuration is important because the service name needs to resolve to the private endpoint address.

## Practical work

The planned Lab 06 exercise included:

- Creating an Azure Load Balancer.
- Configuring frontend and backend pools.
- Adding health probes and load-balancing rules.
- Creating an Application Gateway.
- Configuring listeners and routing rules.
- Checking backend health.
- Accessing a VM through Azure Bastion.
- Understanding how to connect to a VM without assigning it a public IP.

## Troubleshooting scenario

Today's scenario was that a load balancer showed its backend as unhealthy.

I noted the following checks:

1. Verify that the VM is running.
2. Check whether the application is running and listening on the expected port.
3. Review the health probe protocol and port.
4. Check the NSG rules affecting the probe and application traffic.
5. Verify that the VM is part of the correct backend pool.
6. Check the backend health status again after making the correction.

The main thing is to identify whether the issue is with the application, probe configuration or network rules rather than changing settings randomly.

## Blocker

I did not have access to the company Azure subscription, so I could not deploy the load balancer, Application Gateway or Bastion.

I studied the configuration steps and troubleshooting approach, but the actual deployment and testing exercises remain pending.

## Things I want to understand better

1. When should I use Azure Load Balancer instead of Application Gateway?
2. What exactly causes a backend health probe to fail?
3. How does Bastion connect to a VM that has no public IP?
4. Why is private DNS important when using private endpoints?
5. Can an application use both an internal Load Balancer and an Application Gateway?

## My understanding

Today helped me understand the difference between distributing network traffic and securely accessing private resources.

Load Balancer is mainly for distributing TCP and UDP traffic, while Application Gateway provides additional control over web traffic. Bastion provides secure administrative access to VMs, and Private Endpoints help applications connect to Azure services privately.

I still need to configure these services and test an unhealthy backend scenario in an actual Azure environment.
