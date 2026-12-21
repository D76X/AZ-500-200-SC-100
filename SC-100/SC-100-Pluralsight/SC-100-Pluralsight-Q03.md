# Exam Practice Microsoft Cybersecurity Architect (SC-100)

[Exam Practice: Microsoft Cybersecurity Architect (SC-100)](https://app.pluralsight.com/assessment-pe/microsoft-cybersecurity-architect-sc-100)  

Each attempt is randomly generated. Retake the exam to gain confidence.
You have 14 days to complete each attempt before it expires.

---

# Q03

A security architect is designing security requirements for an Azure PaaS environment that includes 
Azure Functions, Azure Service Bus, and Azure Cosmos DB. The organization's policy requires that all 
inter-service communication remain within the Azure private network and that no PaaS service endpoint 
be accessible from the public internet. 

Which two controls are required to implement this network isolation requirement?

Select two options below.

### OPTION 01
Enable Azure Firewall Premium in the virtual network and create FQDN application rules for Service Bus and Cosmos DB.

### OPTION 02
Use a Functions plan that supports private networking, enable outbound VNet Integration, and configure a private endpoint with public network access disabled.

### OPTION 03
Use the legacy Consumption plan and apply network security group rules directly to the function app to block public traffic.

### OPTION 04
Configure private endpoints for Azure Service Bus and Azure Cosmos DB and disable public network access on both services.

---

## Answer

**Selected answers: OPTION 02 and OPTION 04**

The required isolation has two parts:

1. **Secure Azure Functions networking (OPTION 02):** Host the function app on a plan that supports virtual network connectivity, use outbound virtual network integration, and create a private endpoint for inbound access. Disabling public network access on the function app prevents clients from reaching the PaaS endpoint over the public internet. The private endpoint and private IP address provide private inbound access, while virtual network integration provides private outbound access to network-restricted dependencies.

2. **Secure Service Bus and Cosmos DB (OPTION 04):** Configure private endpoints for the Azure Service Bus namespace and Azure Cosmos DB account, then set public network access to **Disabled** on both services. Private endpoints assign private IP addresses from the virtual network, and disabling public network access ensures that neither PaaS service remains publicly accessible.

Together, these controls keep communication between Azure Functions, Service Bus, and Cosmos DB on private paths within the virtual network or Azure backbone network.

---

## Why OPTION 02 is correct

Azure Functions distinguishes inbound networking from outbound networking:

- A private endpoint controls inbound access to the function app by providing a private IP address in a virtual network.
- Virtual network integration controls outbound access from the function app to private endpoints and network-restricted resources.
- Private endpoint support and outbound virtual network integration require a supported hosting plan, such as Elastic Premium or a Dedicated/App Service plan. Flex Consumption also supports both features.

Therefore, selecting a private-network-capable plan, configuring inbound private access, disabling public access, and enabling outbound VNet Integration implements private connectivity for Azure Functions.

## Why OPTION 04 is correct

Azure Private Link creates a private endpoint with a private IP address in the virtual network for the target PaaS service. 
A private endpoint alone may limit connectivity to private IP use, but the policy requires no public endpoint access. 
Disabling public network access on both Service Bus and Cosmos DB closes the public ingress path.

For Azure Service Bus, public network access can be disabled in the namespace networking settings. 
Azure Cosmos DB supports private endpoints and can similarly restrict access to private IP paths.

---

## Why the unselected answers are incorrect

- **OPTION 01 - incorrect.** Azure Firewall Premium can inspect and filter traffic, including FQDN traffic, but enabling it and adding application rules does not by itself create private endpoints or disable public network access on Service Bus or Cosmos DB. FQDN rules are firewall controls for egress traffic, not a substitute for Private Link or public-network-access disablement.

- **OPTION 03 - incorrect.** The legacy Consumption plan does not support a private endpoint or outbound virtual network integration. NSG rules can control traffic at the virtual-network or subnet level, but they do not provide the function app a private endpoint or directly remove public access to PaaS endpoints such as Service Bus and Cosmos DB.

---

## References

1. [Microsoft Learn: Azure Functions networking options](https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options) - describes inbound private endpoints and outbound virtual network integration for supported Functions hosting plans.
2. [Microsoft Learn: Azure Functions Premium plan](https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan) - identifies virtual network connectivity as a Premium-plan capability.
3. [Microsoft Learn: How to use a secured storage account with Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/configure-networking-how-to) - explains virtual network integration and private-network restrictions for Azure Functions.
4. [Microsoft Learn: Integrate Azure Service Bus with Azure Private Link](https://learn.microsoft.com/en-us/azure/service-bus-messaging/private-link-service) - explains Service Bus private endpoints and disabling public network access.
5. [Microsoft Learn: Configure Azure Private Link for Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-configure-private-endpoints) - explains Cosmos DB private endpoints and private IP access.
6. [Microsoft Learn: What is Azure Private Link?](https://learn.microsoft.com/en-us/azure/private-link/private-link-overview) - describes private endpoint IP connectivity and traffic over the Microsoft backbone rather than the public internet.
7. [Microsoft Learn: Azure Private Endpoint overview](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview) - explains private endpoint architecture and access control.