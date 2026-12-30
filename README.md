<picture>
  <source media="(max-width: 740px)" srcset="https://raw.githubusercontent.com/Reliable-Royalty-29/Reliable-Royalty-29/main/assets/dd/cover-mobile.jpg">
  <img src="./assets/dd/cover.jpg" width="100%" alt="Dheeman Das · DevOps Engineer II at SEI · DevOps and site reliability · Azure, Kubernetes and Terraform">
</picture>

<p align="center">
  <a href="https://github.com/Reliable-Royalty-29/Reliable-Royalty-29/blob/main/Dheeman%20Das%20-%20DevOps_Resume.pdf"><img src="./assets/dd/resume.svg" width="132" height="40" alt="View résumé"></a>
  <a href="https://www.linkedin.com/in/dheeman-das/"><img src="./assets/dd/linkedin.svg" width="132" height="40" alt="Connect on LinkedIn"></a>
  <a href="https://reliable-royalty-29.github.io/portfolio/"><img src="./assets/dd/portfolio.svg" width="132" height="40" alt="Explore my portfolio"></a>
  <a href="mailto:dheemandass2912@gmail.com"><img src="./assets/dd/email.svg" width="132" height="40" alt="Email Dheeman"></a>
</p>

I’m **Dheeman**, a DevOps engineer in **Kolkata, India** with **5+ years** building and operating Azure infrastructure. At SEI, I cut Azure DevOps pipeline runtime from **90 minutes to 10** and built a dashboard to spot recurring failures.

<picture>
  <source media="(max-width: 740px)" srcset="https://raw.githubusercontent.com/Reliable-Royalty-29/Reliable-Royalty-29/main/assets/dd/impact-mobile.svg">
  <img src="./assets/dd/impact.svg" width="100%" alt="89% shorter pipeline runs, from 90 minutes to 10. A DORA dashboard for 300+ pipelines. 80+ microservices on Azure Kubernetes Service. 10% lower cloud infrastructure costs.">
</picture>

## Kubernetes in production

- **Traffic migration.** I led the move from NGINX Ingress to Kubernetes Gateway API. I configured HTTP routes and TLS, then staged cutovers across development, QA, UAT and production.
- **Service reliability.** I manage Helm releases for 80+ microservices on Azure Kubernetes Service (AKS) and investigate production incidents.
- **Delivery metrics.** My dashboard runs on AKS and tracks DORA metrics and failure trends across 300+ Azure DevOps pipelines.

## Open source

<a href="https://github.com/Azure/terraform-azurerm-avm-ptn-aks-production/pull/311">
  <picture>
    <source media="(max-width: 740px)" srcset="https://raw.githubusercontent.com/Reliable-Royalty-29/Reliable-Royalty-29/main/assets/dd/azure-pr-mobile.svg">
    <img src="./assets/dd/azure-pr.svg" width="100%" alt="View Azure Verified Modules pull request #311 for AKS upgrade scheduling">
  </picture>
</a>

The AKS Terraform module [fixed the upgrade channel at `patch`](https://github.com/Azure/terraform-azurerm-avm-ptn-aks-production/issues/192) and gave teams no way to schedule maintenance. [My proposed change](https://github.com/Azure/terraform-azurerm-avm-ptn-aks-production/pull/311) lets teams choose a channel and schedule Kubernetes and node OS updates separately. Existing configurations keep their defaults.

## Lab notes

- **[Why won’t this pod start?](https://github.com/Reliable-Royalty-29/kubernetes-troubleshooting)** Reproduce an [image pull failure](https://github.com/Reliable-Royalty-29/kubernetes-troubleshooting/tree/main/ImagePullBackOff), a [crash loop](https://github.com/Reliable-Royalty-29/kubernetes-troubleshooting/tree/main/CrashLoopBackOff) or a [scheduling issue](https://github.com/Reliable-Royalty-29/kubernetes-troubleshooting/tree/main/pods-not-schedulable) in Kubernetes.
- **[What changes after a build?](https://github.com/Reliable-Royalty-29/Multi-Microservice-Deployment-on-AKS)** Follow a Docker image from Azure Pipelines to Azure Container Registry and see how the pipeline updates the Kubernetes manifest.
- **[When is a host under pressure?](https://github.com/Reliable-Royalty-29/cloud-native-monitoring-app)** A small Flask app reads CPU and memory usage with Python’s `psutil` and flags readings above 80%.
- **[How do I provision Azure from a pipeline?](https://github.com/Reliable-Royalty-29/Terraform-Project)** Walk through Terraform remote state and the build and release stages in Azure DevOps.

<details>
<summary><strong>Career, tools and credentials</strong></summary>

### Experience

- **SEI · DevOps Engineer II** — March 2025 to present. I built Azure DevOps agents on AKS, earning SEI’s Pat on the Back award.
- **PwC · Associate DevOps Engineer** — September 2024 to March 2025. I cut Docker build times by 25% with multi-stage builds.
- **Ingram Micro · Cloud Solution Engineer** — July 2021 to September 2024. I built reusable Terraform modules with AzureRM and AzAPI and automated deployments in Azure DevOps.

### Tools I use

- **Infrastructure** · Azure, Terraform, Kubernetes, Helm, Docker
- **Delivery and automation** · Azure DevOps, GitHub Actions, PowerShell, Bash
- **Security** · Wiz, Trivy, SonarQube

### Microsoft credentials

- AZ-900 · Azure Fundamentals
- AZ-104 · Azure Administrator Associate
- AZ-400 · Designing and Implementing Microsoft DevOps Solutions

</details>

---

I’m open to **DevOps and SRE roles**. [Connect on LinkedIn](https://www.linkedin.com/in/dheeman-das/) or [email me](mailto:dheemandass2912@gmail.com). [Read my articles on Medium](https://medium.com/@dheemandas1997).
