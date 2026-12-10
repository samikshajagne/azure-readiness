
# Day 8 – Azure App Service

**Date:** 10 December 2026
**Sprint:** 2
**Duration:** 4 hours
**Topic:** App Service, Deployment Slots and Scaling

## What I studied

Today I moved from virtual machines to Azure App Service.

The main thing I understood is that App Service is a PaaS offering. Instead of managing the underlying VM, operating system and much of the hosting infrastructure, we can focus more on deploying and maintaining the application itself.

I went through the different application runtimes supported by App Service, including .NET, Java, Node.js, Python and PHP.

I also studied App Service plans. The plan determines the compute resources, region, operating system and pricing tier used by the application.

## App Service plans and scaling

I revised the difference between scaling up and scaling out.

- Scale up means moving to a higher pricing tier or a more capable instance.
- Scale out means increasing the number of instances running the application.

I also looked at autoscaling and how application metrics can be used to decide when additional instances are required.

One important point I noted is that multiple applications hosted in the same App Service plan share its underlying compute resources. Scaling the plan can therefore affect all the applications using it.

## Deployment slots

The next topic was deployment slots.

I understood why staging environments are useful before releasing an application to production.

Instead of directly replacing the live version, a new version can first be deployed to a staging slot. After testing it, the staging and production slots can be swapped.

This helps reduce deployment risk and provides a way to switch back to a previously working version when the slot configuration and deployment process are set up correctly.

## Custom domains, TLS and networking

I also covered how a custom domain can be mapped to an App Service application using DNS records.

For production applications, HTTPS and TLS are important because they protect data exchanged between the client and application.

I went through VNet integration as well. It allows an App Service application to access resources inside a virtual network, which is useful when an application needs to communicate with private databases or other internal services.

## Troubleshooting

Today's scenario involved a bad release going live.

I noted that I would first check whether the issue started after the latest deployment. Then I would review the deployment slots and identify which version was running in staging and production.

If the previous working version was available in the other slot, I could use a slot swap to restore it.

After rollback, I would inspect the application logs and Log Stream to identify the startup error before attempting another deployment.

## AI-901 revision

I also covered the planned introduction to AI workloads and Responsible AI principles.

The common AI workload categories I revised were:

- Computer vision.
- Natural language processing.
- Document processing.
- Generative AI.

I also revised the six Responsible AI principles:

1. Fairness.
2. Reliability and safety.
3. Privacy and security.
4. Inclusiveness.
5. Transparency.
6. Accountability.

These principles are important when building AI systems because a working model alone does not guarantee that the solution is safe, fair or reliable.

## Practical work

The planned Lab 09a exercise included:

- Creating an App Service web application.
- Selecting an App Service plan.
- Creating a staging deployment slot.
- Deploying a sample application.
- Swapping staging and production.
- Exploring autoscaling.
- Checking the application after deployment.

## Blocker

The company Azure subscription was still unavailable, so I could not deploy the web application or perform the staging-to-production swap.

The deployment, rollback, autoscaling and log troubleshooting exercises remained pending.

## Things I want to understand better

1. When should I choose App Service instead of deploying an application on a VM?
2. What happens to application settings during a deployment slot swap?
3. How can I make sure a staging deployment does not accidentally use production credentials?
4. What is the difference between scaling an App Service plan and scaling an individual application?
5. How does VNet integration help an application connect to a private database?

## My understanding

Today helped me understand how Azure App Service simplifies application hosting and deployment.

The deployment-slot concept was particularly useful because it connects directly to how backend applications are released in real projects. I also understood that scaling, networking, security and diagnostics need to be considered along with the deployment itself.

I still need to perform the actual deployment and slot-swap exercise in an Azure subscription.
