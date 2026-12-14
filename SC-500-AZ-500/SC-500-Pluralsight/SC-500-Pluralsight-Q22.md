[Exam Practice: Cloud and AI Security Engineer Associate (SC-500)](https://app.pluralsight.com/assessment-pe/cloud-and-ai-security-engineer-associate-sc-500/intro)  

Each attempt is randomly generated. Retake the exam to gain confidence.
You have 14 days to complete each attempt before it expires.

---

# Q22

A security engineer is configuring an Azure Kubernetes Service (AKS) cluster 
and wants to ensure that container images are scanned for vulnerabilities before 
they are deployed to the cluster. 

Which service should be integrated with the AKS cluster to enable registry-level image scanning?

Select one answer option below.

---

### OPTION 01
Azure Container Registry content trust and image signing without Defender integration

### OPTION 02
Microsoft Defender for Containers with Azure Container Registry integration

### OPTION 03
Azure Monitor Container Insights collecting performance and log metrics from the AKS cluster

### OPTION 04
Azure Policy for Kubernetes admission control to block non-compliant pod deployments

---

## Summary

- **Microsoft Defender for Containers**, a Defender for Cloud workload-protection
  plan, provides vulnerability assessment for container images stored in Azure
  Container Registry (ACR).

- When enabled for the subscription, Defender for Containers discovers AKS
  clusters and Azure-native container resources, assesses registry images for
  vulnerabilities, and produces remediation recommendations.

- It can help reduce vulnerable deployments by associating findings with images
  in the registry and, where configured, using gated-deployment rules to audit
  or block deployments that do not meet the organization's policy.

---

## Answer

**Correct answer OPTION 02: Microsoft Defender for Containers (part of Microsoft Defender for Cloud)**

Microsoft Defender for Containers is the Azure service designed for container
security. 

It performs `agentless vulnerability assessment of container registry images and running containers`, 
and continuously re-scans images with findings and remediation guidance. For an AKS environment, 
enabling the Defender for Containers plan integrates Defender for Cloud with the subscription's AKS
clusters and Azure Container Registry resources. 

The integration identifies images that contain vulnerabilities `before and while` they are used in AKS.
[^containers-overview][^containers-enable]

If the assessment platform presents the broader Microsoft Defender for Cloud
name instead of the plan name, choose **Microsoft Defender for Cloud with the
Defender for Containers plan enabled**. Defender for Containers is the
container-specific workload-protection capability within Defender for Cloud.

### Why the unselected answers are incorrect

The following services do not provide the same registry-level container-image
vulnerability assessment:

- **Azure Monitor / Container insights:** collects and visualizes metrics,
  logs, and telemetry from AKS. It does not, by itself, scan ACR image packages
  for known vulnerabilities or provide Defender vulnerability findings.

- **Azure Policy:** can enforce configuration and admission requirements, such
  as approved registries or deployment constraints. Policy alone is a control
  plane for governance; it is not the vulnerability scanner that assesses image
  package content.[^azure-policy]

- **Azure Container Registry Tasks:** can build, patch, or automate workflows
  for images. ACI/ACR tasks and other CI/CD actions may invoke a scanner, but
  ACR Tasks itself is not the Microsoft Defender for Containers registry
  vulnerability-assessment integration described in this question.
  
- **Azure Key Vault:** protects keys and secrets and is not a container image
  vulnerability scanner.

The relevant distinction is that the AKS cluster and registry need a
security assessment service, not merely monitoring or general policy
enforcement. Defender for Containers supplies the vulnerability assessment,
registry integration, and findings required for registry-level image scanning.

### References

[^containers-overview]: [Introduction to Microsoft Defender for Containers](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-containers-introduction) - describes container registry image assessment, vulnerability findings, remediation guidance, and software-supply-chain protection for images in registries.

[^containers-enable]: [Defender for Containers deployment overview](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-containers-deployment-overview) - describes native AKS integration and Azure Container Registry image vulnerability assessment when the Containers plan is enabled for an Azure subscription.

[^azure-policy]: [What is Azure Policy?](https://learn.microsoft.com/en-us/azure/governance/policy/overview) - explains Azure Policy's role in resource configuration compliance and enforcement, distinct from container image vulnerability scanning.

---