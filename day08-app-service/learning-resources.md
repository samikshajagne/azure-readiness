
# Day 8 – Azure App Service

**Date:** 10 December 2026
**Sprint:** 2
**Topic:** App Service, Deployment Slots, Scaling and AI Fundamentals

Today I focused on hosting web applications using Azure App Service. I also covered the basics of deployment slots, scaling, custom domains, TLS and VNet integration.

## 1. YouTube learning resources

These are topic-specific searches for Microsoft and Azure technical walkthroughs.

### 1. Azure App Service explained

https://www.youtube.com/results?search_query=Microsoft+Azure+App+Service+explained

Topics to understand:

- What App Service provides.
- PaaS versus IaaS.
- Supported application runtimes.
- App Service plans.
- Hosting web applications and APIs.

### 2. Azure App Service deployment slots

https://www.youtube.com/results?search_query=Microsoft+Azure+App+Service+deployment+slots

Topics to understand:

- Production and staging slots.
- Testing before production release.
- Slot settings.
- Slot swapping.
- Rolling back a release.

### 3. Azure App Service scaling

https://www.youtube.com/results?search_query=Microsoft+Azure+App+Service+autoscaling

Topics to understand:

- Scale up versus scale out.
- App Service plan pricing tiers.
- Autoscale rules.
- CPU and memory metrics.
- Handling increased application traffic.

### 4. Azure App Service networking

https://www.youtube.com/results?search_query=Microsoft+Azure+App+Service+VNet+integration

Topics to understand:

- VNet integration.
- Private connectivity.
- Access restrictions.
- Inbound versus outbound networking.

**Note:** These are YouTube search links, not individual verified video URLs.

## 2. Microsoft Learn resources

### Azure App Service overview

https://learn.microsoft.com/en-us/azure/app-service/overview

This explains how App Service hosts web applications and APIs without requiring us to manage the underlying virtual machines.

### App Service plans

https://learn.microsoft.com/en-us/azure/app-service/overview-hosting-plans

I used this to understand what an App Service plan controls.

Topics:

- Operating system.
- Region.
- VM instances.
- Pricing tiers.
- Compute resources.
- Features available at different tiers.

An important point is that the App Service plan determines the compute resources available to the applications hosted in it.

### Host a web application with Azure App Service

https://learn.microsoft.com/en-us/training/modules/introduction-to-azure-app-service/

Useful for understanding the basic hosting workflow.

### Deployment slots

https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots

Covers:

- Creating deployment slots.
- Deploying an application to staging.
- Testing before release.
- Swapping staging and production.
- Slot-specific settings.

### Scale an App Service app

https://learn.microsoft.com/en-us/azure/app-service/manage-scale-up

This explains scaling options and the difference between changing the plan's capacity and adding more instances.

### Custom domains

https://learn.microsoft.com/en-us/azure/app-service/overview-custom-domains

Covers how to connect a domain owned by an organisation to an App Service application.

### Secure an App Service application

https://learn.microsoft.com/en-us/azure/app-service/overview-security

Useful for understanding:

- HTTPS-only settings.
- TLS configuration.
- Certificates.
- Secure application settings.
- Key Vault integration.

### VNet integration

https://learn.microsoft.com/en-us/azure/app-service/overview-vnet-integration

Explains how an App Service application can access resources inside a virtual network.

### App Service diagnostics

https://learn.microsoft.com/en-us/azure/app-service/overview-diagnostics

Useful when investigating application errors and performance problems.

## 3. Practical lab

### Lab 09a – Implement Web Apps

https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_09a-Implement_Web_Apps.html

This is the main practical lab for today.

The lab covers:

**Task 1 – Create a web app**

- Create an Azure App Service web app.
- Select a runtime stack and operating system.
- Configure an App Service plan.
- Open the default application URL.

**Task 2 – Create a staging slot**

- Create a staging deployment slot.
- Review the separate staging URL.
- Understand how staging and production are separated.

**Task 3 – Configure deployment**

- Configure the deployment source.
- Deploy the sample application.
- Verify the staging application.

**Task 4 – Swap deployment slots**

- Swap staging with production.
- Verify the application in production.
- Understand how the tested version becomes the live version.

**Task 5 – Configure scaling**

- Explore autoscaling options.
- Review instance settings.
- Understand how application traffic can affect scaling.

The lab requires an Azure subscription.

## 4. Troubleshooting practice

### Scenario: A bad application release is live

The planned exercise is to use deployment slots to roll back a bad release.

My troubleshooting approach:

1. Identify whether the issue started after the latest deployment.
2. Check the staging and production slots.
3. Review which version is running in each slot.
4. Use a slot swap to restore the previously working version, if the slot configuration and release history support it.
5. Check the application again.
6. Investigate the startup error using Log Stream and application diagnostics.

### Other checks

- Review application settings.
- Check runtime and startup configuration.
- Inspect application logs.
- Verify the deployment source and latest deployment status.
- Check whether the App Service plan has enough capacity.

## 5. AI-901 – Introduction to AI workloads and Responsible AI

**Planned duration:** 25 minutes

### Microsoft Learn – Azure AI Fundamentals

https://learn.microsoft.com/en-us/credentials/certifications/azure-ai-fundamentals/

### AI-901 study guide

https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/AI-900

The AI-900 study guide is useful background for the AI workload and responsible AI concepts in today's session. The current certification page identifies AI-901 as the Azure AI Fundamentals exam, so I should use the current AI-901 objectives when preparing for that exam.

Topics to revise:

**Common AI workloads**

- Computer vision.
- Natural language processing.
- Document processing.
- Generative AI.

**Responsible AI principles**

- Fairness.
- Reliability and safety.
- Privacy and security.
- Inclusiveness.
- Transparency.
- Accountability.

### Responsible AI in Azure workloads

https://learn.microsoft.com/en-us/azure/well-architected/ai/responsible-ai

This provides additional guidance on applying responsible AI principles when designing and operating AI systems.

## 6. Practical checklist

### App Service

- [ ] Understand App Service and PaaS.
- [ ] Compare App Service pricing tiers.
- [ ] Understand App Service plans.
- [ ] Deploy a sample web application.
- [ ] Open and verify the default domain.

### Deployment and scaling

- [ ] Create a staging slot.
- [ ] Deploy an application to staging.
- [ ] Verify the staging URL.
- [ ] Swap staging and production.
- [ ] Understand rollback using deployment slots.
- [ ] Explore autoscaling.

### Security and networking

- [ ] Understand custom domain mapping.
- [ ] Review HTTPS and TLS settings.
- [ ] Understand VNet integration.
- [ ] Review application settings and diagnostics.

### AI fundamentals

- [ ] Identify common AI workloads.
- [ ] Revise the six Responsible AI principles.
- [ ] Understand the difference between traditional AI workloads and generative AI.

**Access note:** App Service deployment, slot swapping, autoscaling and log troubleshooting require subscription access. These practical exercises remain pending until access is provided.
