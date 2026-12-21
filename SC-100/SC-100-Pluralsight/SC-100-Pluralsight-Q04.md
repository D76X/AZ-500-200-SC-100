# Exam Practice Microsoft Cybersecurity Architect (SC-100)

[Exam Practice: Microsoft Cybersecurity Architect (SC-100)](https://app.pluralsight.com/assessment-pe/microsoft-cybersecurity-architect-sc-100)  

Each attempt is randomly generated. Retake the exam to gain confidence.
You have 14 days to complete each attempt before it expires.

---

# Q04

A multinational organization is designing a Defender for Cloud architecture for 
Azure, AWS, on-premises servers, and Azure Kubernetes Service (AKS). 
The design must provide posture assessment across all four environments and 
runtime threat protection for the AKS workloads. 

Which three components should be included?

Select three options below.

### OPTION 01
Defender for Cloud native connector configured for the AWS account

### OPTION 02
Azure Arc Connected Machine agent deployed on on-premises servers

### OPTION 03
Microsoft Sentinel workspace linked to all four environments via data connectors

### OPTION 04
Defender for Containers with Kubernetes API access and Defender sensor for the AKS cluster

### OPTION 05
Azure Policy guest configuration extension deployed to all on-premises servers

---

# Answer

**Selected answers: OPTION 01, OPTION 02, and OPTION 04**

## Why each selected answer is correct

### OPTION 01 - Correct

The Defender for Cloud native AWS connector onboards the AWS account and discovers AWS resources for cloud security posture management. This is the required cloud connection for assessing AWS resources and viewing the resulting recommendations in Defender for Cloud.

### OPTION 02 - Correct

The Azure Arc Connected Machine agent onboards on-premises servers as Azure resources. Defender for Cloud can then assess those non-Azure machines like Azure resources, add them to inventory, and evaluate their security posture. Onboarding with Azure Arc is the recommended method for Defender for Cloud monitoring of on-premises machines.

### OPTION 04 - Correct

The Defender for Containers plan must be enabled for the AKS cluster. For the full AKS protection requirement, enable Kubernetes API access for cluster inventory, metadata, and configuration posture analysis, and enable the Defender sensor for runtime telemetry and runtime threat protection. The sensor is deployed to the AKS nodes and detects threats from process, network, and Kubernetes events.

---

## Why each unselected answer is not correct

### OPTION 03 - Not selected

Microsoft Sentinel is a security information and event management (SIEM) and 
security orchestration, automation, and response (SOAR) platform. 
Its Defender for Cloud connector ingests Defender for Cloud alerts and synchronizes alert status, 
but Sentinel does not itself establish Defender for Cloud posture assessment or 
deploy the Defender for Containers runtime sensor. 
A Sentinel workspace would be an operational/security-analytics integration, not one of the 
three components required to create this posture and runtime-protection architecture.

### OPTION 05 - Not selected

The Azure machine configuration extension (formerly the Azure Policy guest configuration extension) is not 
the primary on-premises onboarding mechanism. On-premises machines should first be onboarded with Azure Arc. 
Azure Arc-enabled servers receive the machine configuration extension by default for applicable OS-baseline 
assessment, so manually deploying the extension to all on-premises servers is not the best required component 
and does not, by itself, connect the servers to Defender for Cloud.

## References

- [Connect AWS accounts to Microsoft Defender for Cloud](https://learn.microsoft.com/azure/defender-for-cloud/quickstart-onboard-aws) - native AWS connector, AWS resource discovery, posture assessment, recommendations, and alerts.
- [Connect your non-Azure machines to Microsoft Defender for Cloud](https://learn.microsoft.com/azure/defender-for-cloud/quickstart-onboard-machines) - Azure Arc is the recommended way to onboard on-premises machines for Defender for Cloud monitoring.
- [Overview of Azure Arc-enabled servers](https://learn.microsoft.com/azure/azure-arc/servers/overview) - Azure Arc connects hybrid machines to Azure and enables Azure resource management and Azure services.
- [Enable Defender for Containers in Microsoft Defender for Cloud](https://learn.microsoft.com/azure/defender-for-cloud/defender-for-containers-enable-plan) - AKS components, including Kubernetes API access and the Defender sensor.
- [Defender for Containers architecture](https://learn.microsoft.com/azure/defender-for-cloud/defender-for-containers-architecture) - Kubernetes API access for posture; Defender sensor for runtime telemetry and threat protection.
- [Operating system misconfigurations](https://learn.microsoft.com/azure/defender-for-cloud/operating-system-misconfiguration) - the Azure machine configuration extension is enabled for supported on-premises machines that are onboarded to Azure Arc, and it performs OS-baseline assessment.
- [Ingest Microsoft Defender for Cloud alerts to Microsoft Sentinel](https://learn.microsoft.com/azure/sentinel/connect-defender-for-cloud) - Sentinel ingests Defender for Cloud alerts for investigation and response; it is not the posture-assessment or runtime-protection deployment mechanism.

---
