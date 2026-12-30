[Exam Practice: Microsoft Certified: Designing and Implementing Microsoft Azure Networking Solutions (AZ-700)](https://app.pluralsight.com/assessment-pe/designing-and-implementing-microsoft-azure-networking-solutions-az-700/exam)  

Each attempt is randomly generated. Retake the exam to gain confidence.
You have 14 days to complete each attempt before it expires.

---

# Q04

Fabrikam Corporation architects a complex Azure networking topology with hub-and-spoke design supporting web applications, APIs, microservices, and database systems across multiple regions. The security team must position Azure Firewall, Network Security Groups, Web Application Firewall, and DDoS Protection in optimal locations to provide comprehensive defense-in-depth while maintaining application performance and operational efficiency. Which security tool placement strategy provides the most effective protection coverage for their complex topology?

### OPTION 01
Configure Azure Firewall in every spoke virtual network for distributed traffic filtering, implement Network Security Groups only on virtual machine network interfaces for granular control, deploy Web Application Firewall through Azure Front Door for global protection, and apply DDoS Protection Basic across all virtual networks for cost optimization.

### OPTION 02
Implement Azure Firewall at subnet boundaries within spoke networks for local traffic control, configure Network Security Groups at virtual network level for broad policy enforcement, deploy Web Application Firewall through third-party solutions for advanced protection, and enable DDoS Protection across hybrid network connections.

### OPTION 03
Deploy Azure Firewall in hub virtual networks for centralized internet filtering and inter-spoke traffic inspection, implement Network Security Groups at subnet level in spoke networks for micro-segmentation, position Web Application Firewall at Azure Application Gateway for web application protection, and enable DDoS Protection Standard on virtual networks hosting public-facing resources.

### OPTION 04
Position Network Security Groups in hub networks for centralized security rule management, deploy Azure Firewall at Application Gateway level for web traffic filtering, implement Web Application Firewall at virtual machine level for endpoint protection, and configure DDoS Protection Standard only for internet-facing applications.

---

The third option is the correct Azure network security architecture: deploy Azure Firewall in hub virtual networks for centralized internet filtering and inter-spoke inspection, apply Network Security Groups (NSGs) at the subnet level in spoke networks for micro-segmentation, place Web Application Firewall (WAF) on Azure Application Gateway (or Front Door, depending on global vs. regional routing), and enable DDoS Protection on virtual networks hosting public-facing resources. [1] (https://learn.microsoft.com/en-us/azure/ddos-protection/ddos-protection-reference-architectures?googsrc=ai-uk), [2] (https://learn.microsoft.com/en-us/azure/networking/security/network-security?googsrc=ai-uk)

Why the third option works

• Hub-and-spoke Azure Firewall: Centralizes egress/inter-spoke routing and policy enforcement in one place instead of duplicating firewalls across every spoke.
• Subnet-level NSGs in spokes: Provides clean micro-segmentation between tiers (web, app, data) while pairing naturally with a hub firewall.
• WAF on Application Gateway: Protects HTTP/HTTPS traffic against common web exploits at Layer 7 (and can be paired with Azure Front Door for global edge routing).
• DDoS Protection on public-facing VNets: Targets network-layer mitigation where public-facing resources sit, per Azure DDoS Protection reference architectures. [1] (https://www.apps4rent.com/blog/azure-firewall-vs-network-security-groups-nsgs/?googsrc=ai-uk), [2] (https://notes.kodekloud.com/docs/AZ-305-Microsoft-Azure-Solutions-Architect-Expert/Design-a-network-architecture/Design-for-network-security-and-application-protection/page?googsrc=ai-uk), [3] (https://learn.microsoft.com/en-us/azure/ddos-protection/ddos-protection-reference-architectures?googsrc=ai-uk), [4] (https://learn.microsoft.com/en-us/azure/networking/security/network-security?googsrc=ai-uk)

Why the other options fall short

• First option: Putting Azure Firewall in every spoke adds unnecessary cost and operational overhead; NSGs belong on subnets (not only NICs) for consistent tier boundaries.
• Second option: NSGs are not assigned at the VNet level in Azure, and Azure Firewall isn't placed at subnet boundaries like an NSG.
• Fourth option: Azure Firewall does not live at the Application Gateway layer, WAF is not a VM-level endpoint agent, and hub NSGs alone don't replace spoke-subnet segmentation. [1] (https://www.apps4rent.com/blog/azure-firewall-vs-network-security-groups-nsgs/?googsrc=ai-uk), [2] (https://learn.microsoft.com/en-us/azure/networking/security/network-security?googsrc=ai-uk)

---