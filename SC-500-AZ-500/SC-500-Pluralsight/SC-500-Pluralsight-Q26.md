[Exam Practice: Cloud and AI Security Engineer Associate (SC-500)](https://app.pluralsight.com/assessment-pe/cloud-and-ai-security-engineer-associate-sc-500/intro)  

Each attempt is randomly generated. Retake the exam to gain confidence.
You have 14 days to complete each attempt before it expires.

---

# Q26

An organization operates workloads across Azure, AWS, and GCP. 
The security team needs to identify and prioritize chains of exposures that an adversary 
could traverse across the connected cloud environments by correlating resource exposure, 
identity permissions, and access to sensitive data.

Which Defender for Cloud capability should the organization use?

Select one answer option below.

---

### OPTION 01
Defender for DevOps with infrastructure-as-code scanning

### OPTION 02
Microsoft Sentinel with multicloud data connectors and security workbooks

### OPTION 03
Defender for Servers Plan 2 with Microsoft Defender Vulnerability Management

### OPTION 04
Defender CSPM with attack path analysis

---

# ANSWER

**OPTION 04: Defender CSPM with attack path analysis**

## Why the selected answer is correct

`Defender Cloud Security Posture Management (Defender CSPM)` provides the contextual cloud security graph 
used to correlate cloud resources, internet exposure, lateral-movement possibilities, identity and permissions, vulnerabilities, and sensitive-data targets across a multicloud environment. 

Attack path analysis uses that graph and a proprietary algorithm to find exploitable, 
externally initiated chains and rank them by risk factors such as exposure, permissions, and 
movement toward critical assets.

This is the capability that directly matches the scenario:

- It is available across Azure, AWS, and GCP resources.
- It identifies chains that begin at an exposed resource or other external entry point.
- It follows available permissions and identities through the environment.
- It continues to critical targets, including resources that contain sensitive data.
- It prioritizes the resulting attack paths so the security team can address the highest-risk break-the-path remediation first.

The `Cloud Security Explorer` is `also part of Defender CSPM` and can run graph-based queries 
for similar context, but the specific feature that automatically identifies and prioritizes 
attacker paths is **attack path analysis**.

---

## Why each unselected answer is incorrect

- **OPTION 01 — Defender for DevOps with infrastructure-as-code scanning:** 
Defender for DevOps protects code-to-cloud workflows and scans code, secrets, dependencies, and 
infrastructure-as-code configurations. It can help prevent insecure configurations from reaching 
the cloud and correlate code findings with cloud context, but it does not provide the required 
correlation of live resource exposure, permissions, lateral movement, and sensitive-data access 
across Azure, AWS, and GCP as an automatically prioritized attack path.

- **OPTION 02 — Microsoft Sentinel with multicloud data connectors and security workbooks:** 
Microsoft Sentinel is a cloud-native security information and event management (SIEM) and 
security orchestration platform (SOAR). Multicloud connectors can collect AWS, GCP, and Azure data, 
and workbooks can visualize or analyze it, but Sentinel does not inherently use Defender for Cloud's 
attack-path graph to model resource exposure, effective identity permissions, lateral movement, and 
access to sensitive data. 
Sentinel could help investigate or correlate alerts after data is collected, but it is not 
the Defender for Cloud capability requested for identifying and prioritizing the exposure chains.

- **OPTION 03 — Defender for Servers Plan 2 with Microsoft Defender Vulnerability Management:** 
Defender for Servers Plan 2 protects servers and provides machine vulnerability and security recommendations. 
Microsoft Defender Vulnerability Management helps identify and assess vulnerabilities on endpoints and cloud machines. 
This is useful for one part of an attack chain, but it does not model the complete chain across cloud resources 
and identities or correlate permissions and sensitive-data access into prioritized attacker paths across 
Azure, AWS, and GCP.

## References

1. [Work with attack paths - Microsoft Learn](https://learn.microsoft.com/security-exposure-management/work-attack-paths-overview) - Describes cloud attack paths as routes an adversary can use to move laterally in Azure, AWS, and GCP environments and explains that they are based on real, externally exploitable risks.
2. [Identify and remediate attack paths in Microsoft Defender for Cloud - Microsoft Learn](https://learn.microsoft.com/azure/defender-for-cloud/how-to-manage-attack-path) - Explains that Defender for Cloud locates potential attack paths in a multicloud environment, prioritizes real external threats, and provides break-the-path remediation recommendations.
3. [Security explorer and attack paths in Microsoft Defender for Cloud - Microsoft Learn](https://learn.microsoft.com/azure/defender-for-cloud/concept-attack-path) - Defines an attack path as an externally reachable entry point leading through lateral movement and identity permissions to critical assets such as sensitive-data stores. It also describes the cloud security graph and risk factors used for attack-path analysis.
4. [Protect your resources with Defender CSPM - Microsoft Learn](https://learn.microsoft.com/azure/defender-for-cloud/tutorial-enable-cspm-plan) - Lists Defender CSPM capabilities including cloud security explorer, attack path analysis, agentless scanning, sensitive-data discovery, and cloud infrastructure entitlement management.
5. [Overview of Microsoft Defender for Cloud DevOps security - Microsoft Learn](https://learn.microsoft.com/azure/defender-for-cloud/defender-for-devops-introduction) - Shows that Defender for DevOps focuses on code, secrets, dependencies, infrastructure-as-code, and code-to-cloud posture rather than live attack-path analysis.
6. [Plan Defender for Servers deployment - Microsoft Learn](https://learn.microsoft.com/azure/defender-for-cloud/plan-defender-for-servers) - Documents Defender for Servers machine protection, posture recommendations, AWS/GCP onboarding, and server-specific operating-system and threat protections.
7. [Defender for Servers overview - Microsoft Learn](https://learn.microsoft.com/azure/defender-for-cloud/defender-for-servers-overview) - Describes Defender for Servers Plan 1 and Plan 2 capabilities, including vulnerability assessments and server protections, versus Defender CSPM attack-path and posture capabilities.
8. [Microsoft Defender Vulnerability Management - Microsoft Learn](https://learn.microsoft.com/defender-vulnerability-management/defender-vulnerability-management) - Documents vulnerability assessment and risk-based vulnerability management for devices and workloads.
9. [Microsoft Sentinel data connectors - Microsoft Learn](https://learn.microsoft.com/azure/sentinel/connect-data-sources) - Covers collecting security data from services and devices into Microsoft Sentinel for SIEM/SOAR use.
10. [Microsoft security solutions for AWS - Microsoft Learn](https://learn.microsoft.com/azure/architecture/guide/aws/aws-azure-security-solutions) - Describes Defender CSPM for AWS resource metadata, IAM permissions, attack-path analysis, identity-exposure analysis, and sensitive-data posture, while distinguishing CSPM posture capabilities from Sentinel data collection.