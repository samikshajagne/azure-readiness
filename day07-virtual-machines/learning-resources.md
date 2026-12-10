
# Day 7 – Azure Virtual Machines

**Date:** 9 December 2026
**Sprint:** 2
**Topic:** Virtual Machines, Disks, Availability and Scale Sets

Today I moved into Azure compute services, starting with Virtual Machines. I focused on how VMs are selected, deployed, maintained and monitored.

## 1. YouTube learning resources

I have included topic-specific YouTube searches so I can choose the relevant Microsoft Learn or Microsoft Azure videos.

### 1. Azure Virtual Machines

https://www.youtube.com/results?search_query=Microsoft+Azure+Virtual+Machines+explained

Topics to understand:

- What an Azure VM is.
- VM sizes and families.
- Linux and Windows VMs.
- CPU, memory and disk selection.
- VM deployment and configuration.

### 2. Azure Managed Disks

https://www.youtube.com/results?search_query=Microsoft+Azure+Managed+Disks+explained

Topics to understand:

- OS disks and data disks.
- Standard HDD, Standard SSD and Premium SSD.
- Disk performance and capacity.
- Disk resizing.
- Disk snapshots.

### 3. Availability Zones and Virtual Machine Scale Sets

https://www.youtube.com/results?search_query=Microsoft+Azure+Availability+Zones+Virtual+Machine+Scale+Sets

Topics to understand:

- Availability sets versus availability zones.
- Fault domains and update domains.
- VM Scale Sets.
- Autoscaling.
- Instance health.

### 4. Azure VM troubleshooting

https://www.youtube.com/results?search_query=Microsoft+Azure+VM+boot+diagnostics+troubleshooting

Topics to understand:

- Boot diagnostics.
- Serial console.
- VM status and connectivity.
- Common startup problems.
- VM extensions.

## 2. Microsoft Learn resources

### Azure Virtual Machines overview

https://learn.microsoft.com/en-us/azure/virtual-machines/overview

I used this as the starting point for understanding how Azure VMs work and where they are useful.

### Create a Windows virtual machine

https://learn.microsoft.com/en-us/azure/virtual-machines/windows/quick-create-portal

A step-by-step guide to deploying a Windows VM through the Azure Portal.

### Create a Linux virtual machine

https://learn.microsoft.com/en-us/azure/virtual-machines/linux/quick-create-portal

Useful for understanding Linux VM deployment and SSH connectivity.

### Azure VM sizes

https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/overview

Covers VM sizes and their CPU, memory, storage and network capabilities.

Important points:

- General purpose VMs.
- Compute-optimised VMs.
- Memory-optimised VMs.
- Storage-optimised VMs.
- GPU-enabled VMs.

### Managed disks

https://learn.microsoft.com/en-us/azure/virtual-machines/managed-disks-overview

Covers:

- OS disks.
- Data disks.
- Temporary disks.
- Disk performance tiers.
- Disk redundancy.
- Disk snapshots.

### Expand a managed disk

https://learn.microsoft.com/en-us/azure/virtual-machines/windows/expand-disks

Useful for understanding how to increase disk capacity.

Increasing the managed disk size is not always the final step. The operating system may also need its partition or filesystem extended.

### Availability options

https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview

This explains how availability zones help protect workloads against failures affecting an individual datacentre location.

### Virtual Machine Scale Sets

https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/overview

Covers how multiple VM instances can be managed as a group.

Topics:

- Instance count.
- Scaling.
- Autoscaling.
- Load balancing.
- Instance upgrades.

### Azure VM extensions

https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/overview

Explains how extensions help configure, monitor and automate tasks on virtual machines after deployment.

### Boot diagnostics

https://learn.microsoft.com/en-us/azure/virtual-machines/boot-diagnostics

Useful when a VM is not starting correctly or is stuck during boot.

### Troubleshoot Azure VM connectivity

https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/windows/troubleshoot-rdp-connection

A reference for investigating remote desktop connectivity issues with Windows VMs.

## 3. Practical lab

### Lab 08 – Manage Virtual Machines

https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_08-Manage_Virtual_Machines.html

This is the main practical lab for today's session.

Things to practise:

**VM deployment**

- Create a virtual machine.
- Select an appropriate VM size.
- Configure networking.
- Review OS disk settings.
- Connect to the VM.

**VM management**

- Start, stop and restart a VM.
- Resize a VM.
- Review VM properties.
- Configure VM extensions.

**Disk management**

- Attach a data disk.
- Increase disk capacity.
- Understand the operating-system-level disk expansion step.

**Availability and scaling**

- Explore availability options.
- Understand VM Scale Sets.
- Review instance count and autoscaling settings.

## 4. Troubleshooting practice

### Scenario: VM is unreachable

When a VM cannot be accessed, I would check:

1. Whether the VM is running.
2. Whether boot diagnostics shows any startup errors.
3. Whether the VM has the correct network configuration.
4. Whether NSG rules allow the required traffic.
5. Whether the correct RDP or SSH connection details are being used.
6. Whether the operating system and relevant services are running.

### Scenario: Disk space is insufficient

Things to check:

1. Current managed disk capacity.
2. Whether the disk can be expanded.
3. Whether the OS partition needs to be extended.
4. Whether the filesystem recognises the additional space.

### Scenario: VM needs more capacity

Before resizing:

- Check the current VM size.
- Identify the CPU and memory requirements.
- Check whether the target size is available in the region and availability zone.
- Review any resize-related downtime or capacity constraints.

## 5. Practical checklist

- [ ] Understand VM size families.
- [ ] Compare general-purpose and compute-optimised VMs.
- [ ] Understand OS disks and data disks.
- [ ] Compare managed disk types.
- [ ] Understand availability zones.
- [ ] Explore VM Scale Sets and autoscaling.
- [ ] Understand VM extensions.
- [ ] Review boot diagnostics.
- [ ] Practise VM resizing.
- [ ] Understand the complete disk expansion process.
- [ ] Troubleshoot a VM that cannot be reached.

**Access note:** The deployment, resizing, disk expansion and troubleshooting exercises require Azure subscription access. They remain pending until access is provided.
