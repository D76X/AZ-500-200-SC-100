# Exam Practice Microsoft Cybersecurity Architect (SC-100)

[Exam Practice: Microsoft Cybersecurity Architect (SC-100)](https://app.pluralsight.com/assessment-pe/microsoft-cybersecurity-architect-sc-100)  

Each attempt is randomly generated. Retake the exam to gain confidence.
You have 14 days to complete each attempt before it expires.

---

# Q05

An organization's security policy prohibits administrators from reaching Azure production 
virtual machines through internet-exposed RDP or SSH endpoints. 
The VMs must have no public IP addresses, and all administrator activity must be retained for audit. 

Which Azure service meets these requirements without a VPN gateway or separately managed jump server?

Select one answer option below.

### OPTION 01
Microsoft Entra PIM just-in-time network access policies scoped to the production virtual network

### OPTION 02
Azure Private Link endpoints configured for each VM's management interface with Azure Monitor capturing network flow logs

### OPTION 03
Azure Bastion Premium with session recording enabled in the production virtual network

### OPTION 04
Microsoft Defender for Cloud just-in-time VM access with NSG rules scoped to administrator source IP addresses

---

# Answer

**Selected answer: OPTION 03**

## Why the selected answer is correct

### OPTION 03 - Correct

Azure Bastion Premium provides secure RDP and SSH connectivity to virtual machines 
through the Azure portal or supported native clients. Azure Bastion connects to the 
VM over its private IP address, so the VM does not need a public IP address and RDP 
or SSH does not need to be exposed directly to the internet. 

Bastion is deployed as a managed platform service in a virtual network, so it does not 
require a separately administered jump server or VPN.

The Premium SKU also provides graphical session recording for RDP and SSH connections 
made through the Bastion host. When a session ends or is disconnected, the recording is 
stored in a configured Azure Storage blob container, where it can be viewed in the Azure portal. 

Because the feature records all sessions that go through a recording-enabled Bastion host, it 
satisfies the audit requirement for administrator sessions.

---

## Why each unselected answer is not correct

### OPTION 01 - Not selected

Microsoft Entra Privileged Identity Management (PIM) controls privileged role assignments 
by providing time-bound, approval-based, and auditable just-in-time activation of roles. 
PIM does not, by itself, provide the network connection path to Azure virtual machines or 
replace Bastion. It is an identity and privileged-access governance service, 
not a virtual-network RDP/SSH gateway. 
A PIM role activation may be combined with a connection method, 
but “PIM just-in-time network access policies scoped to a production virtual network” 
is not the network service that opens private management connectivity or records VM sessions.

### OPTION 02 - Not selected

Azure Private Link provides private endpoints for supported Azure services, but 
it is not a general RDP/SSH remote-management service for Azure virtual machines. 
A private endpoint does not provide the graphical or command-line VM session experience supplied by Bastion. 
Azure Monitor network flow logs can record network traffic metadata, but they do not 
retain graphical RDP/SSH administrator session recordings or prove the full administrator activity 
performed in the session.

### OPTION 04 - Not selected

`Microsoft Defender for Cloud just-in-time (JIT) VM access` temporarily modifies NSG or 
Azure Firewall rules to open selected management ports. This can reduce exposure, but 
it is not a replacement for a private RDP/SSH endpoint and it does not itself create or preserve 
a VM session recording. JIT access also requires a supported NSG or firewall configuration and 
is oriented toward temporarily allowing source-IP-specific access to management ports; it is not 
a managed Bastion-style private connection service and does not meet the no-internet-exposed-RDP/SSH or 
session-retention requirements without additional solutions.

## References

- [What is Azure Bastion?](https://learn.microsoft.com/en-us/azure/bastion/bastion-overview) - describes fully managed RDP/SSH connectivity over TLS, private-IP connections to VMs, and the Premium SKU's session-recording and private-only capabilities.
- [Configure Bastion session recording](https://learn.microsoft.com/en-us/azure/bastion/session-recording) - states that the Premium SKU is required and that RDP/SSH graphical sessions are stored in an Azure Storage blob container after the session ends or disconnects.
- [Choose the right Azure Bastion SKU](https://learn.microsoft.com/en-us/azure/bastion/bastion-sku-comparison) - compares Bastion tiers and identifies the Premium features.
- [What is Microsoft Entra Privileged Identity Management?](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure) - describes PIM's role activation, approval, time-bound assignment, and audit capabilities; PIM is not an RDP/SSH network gateway.
- [What is Azure Private Link?](https://learn.microsoft.com/en-us/azure/private-link/private-link-overview) - describes private connectivity to supported Azure services through private endpoints.
- [Enable just-in-time access](https://learn.microsoft.com/en-us/azure/defender-for-cloud/just-in-time-access-usage) - explains that Defender JIT temporarily opens selected ports through NSGs or firewalls, and that it provides access-log auditing rather than graphical session recording.
- [Just-in-time machine access in Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/just-in-time-access-usage) - supporting reference for JIT configuration, source-IP restrictions, and audit activity.

---