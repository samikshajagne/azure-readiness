
# Day 7 – Azure Virtual Machines

**Date:** 9 December 2026
**Sprint:** 2
**Duration:** 4 hours
**Topic:** Virtual Machines, Disks and Scaling

## What I studied

Today I started the compute section of the programme with Azure Virtual Machines.

I went through how Azure VMs work and what needs to be considered before deploying one. A VM is basically a virtual computer running in Azure, where we choose the operating system, CPU, memory, storage and network configuration depending on the workload.

I also looked at different VM size families. General-purpose VMs are suitable for balanced workloads, while compute-optimised VMs provide more CPU capacity relative to memory. Memory-optimised VMs are useful when an application needs more RAM.

This made me realise that selecting a VM size is not just about choosing the biggest option. It should depend on what the application actually needs.

## VM storage and managed disks

I studied Azure Managed Disks and the different disks attached to a VM.

The main types I went through were:

- OS disk – contains the operating system.
- Data disk – provides additional storage for application data.
- Temporary disk – provides temporary storage and should not be used for data that needs to persist.

I also revised the different managed disk performance options, including Standard HDD, Standard SSD and Premium SSD.

One important thing I noted is that increasing the size of a managed disk does not necessarily mean the operating system will immediately show the extra space. The partition or filesystem may also need to be extended.

## Availability and VM Scale Sets

I went through availability zones and how they help improve application availability by distributing resources across physically separate locations within a region.

I also studied Virtual Machine Scale Sets.

A Scale Set helps manage multiple VM instances together. Instead of manually creating and managing each instance, the group can be scaled based on workload requirements.

I looked at:

- Instance count.
- Autoscaling.
- Load balancing.
- Instance health.
- Scaling rules.

## VM extensions and diagnostics

I also covered VM extensions, which are used to perform configuration and management tasks on virtual machines.

Boot diagnostics was another important topic. It helps investigate startup problems by providing diagnostic information about the VM's boot process.

For an unreachable VM, I noted that checking only its running status is not enough. The issue could be related to boot, networking, security rules or the operating system itself.

## Practical work

The planned Lab 08 exercise included:

- Deploying a virtual machine.
- Selecting a suitable VM size.
- Reviewing disk and network configuration.
- Managing the VM.
- Resizing the VM.
- Expanding a managed disk.
- Exploring VM extensions and diagnostics.
- Understanding VM Scale Sets and autoscaling.

## Troubleshooting scenario

Today's scenario was a VM that could not be reached.

I noted that I would first check whether the VM was running and then review boot diagnostics.

After that, I would check the network configuration, NSG rules and the connection method. If the VM was running but RDP or SSH was failing, I would investigate the relevant port and operating-system service.

For disk expansion, I would verify both the managed disk size in Azure and the available space inside the operating system.

## Blocker

The company Azure subscription was still unavailable, so I could not deploy a VM or perform the resizing and disk expansion exercises.

I studied the deployment and troubleshooting steps, but the actual Azure operations and screenshots remained pending.

## Things I want to understand better

1. How do I decide which VM size is suitable for a backend application?
2. What is the practical difference between availability sets and availability zones?
3. What happens to a VM when its size is changed?
4. Why does the operating system sometimes need a separate disk expansion step?
5. How does autoscaling decide when to add or remove VM instances?

## My understanding

Today helped me understand that managing a VM involves more than deploying it and connecting to it.

Storage, sizing, availability, diagnostics and scaling all need to be considered. I also understood why boot diagnostics and network troubleshooting are important when a VM becomes unreachable.

I still need to perform the actual VM deployment and management exercises in an Azure subscription.
