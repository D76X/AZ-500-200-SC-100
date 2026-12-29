[Exam Practice: Cloud and AI Security Engineer Associate (SC-500)](https://app.pluralsight.com/assessment-pe/cloud-and-ai-security-engineer-associate-sc-500/intro)  

Each attempt is randomly generated. Retake the exam to gain confidence.
You have 14 days to complete each attempt before it expires.

---

# Q27

A company runs a customer-facing REST API on Azure Container Apps within 
a Container Apps environment that also hosts several internal-only apps 
used by other teams. 

The security team is finalizing the configuration and has the following requirements:

1. The public-facing API must authenticate to an Azure Cosmos DB account without any credentials stored in its configuration.

2. The public-facing API must remain reachable from the public internet.

3. If the public-facing API container is compromised, an attacker must not be able to use it to reach the internal-only container apps over the network.

Which combination of configurations meets all three requirements?

---

### OPTION 01
Assign the container app a system-assigned managed identity with an RBAC role scoped to the Cosmos DB account, and set the internal-only apps' ingress setting to Internal within the same Container Apps environment as the public-facing API

### OPTION 02
Configure Dapr service invocation with mutual TLS between the container apps, and rely on the public-facing API's external ingress setting to prevent inbound connections from the internal apps

### OPTION 03
Store the Cosmos DB connection string in Azure Key Vault and configure a Key Vault reference in the container app's environment variables, and deploy all apps in the same Container Apps environment with a network security group applied directly to the environment

### OPTION 04
Assign the container app a system-assigned managed identity with an RBAC role scoped to the Cosmos DB account, and deploy the internal-only apps in a separate Container Apps environment from the public-facing API, restricting traffic between the two environments' subnets with network security groups

---

# ANSWER

**OPTION 04: Assign a system-assigned managed identity with an account-scoped Cosmos DB RBAC role, and isolate the internal apps in a separate Container Apps environment with NSG subnet restrictions**

## Why the selected answer is correct

- **Credential-free Cosmos DB authentication:** A system-assigned managed identity is tied to the public-facing container app and provides Microsoft Entra authentication to protected resources. Assigning the app an appropriate Cosmos DB data-plane RBAC role at the Cosmos DB account scope lets the app access Cosmos DB without an account key or connection string stored in the app configuration.

- **Public reachability:** The public-facing app must use external ingress in its external or public Container Apps environment. External ingress exposes the app through the environment's public endpoint when public network access is enabled.

- **Network isolation:** Container Apps apps in the same environment can communicate through the platform's built-in DNS and routing, even if the target app has internal ingress. Internal ingress makes an app reachable only from other apps in the same environment; it does not establish a security boundary between apps in that environment.

Deploying the internal-only apps in a separate Container Apps environment creates a separate environment boundary. When both environments use integrated subnets, NSG rules on those subnets can restrict traffic between the public API subnet and the internal-app subnet. This limits what a compromised public API can initiate against the internal apps.

---

## Why each unselected answer is incorrect

- **OPTION 01 — Managed identity plus internal ingress for the internal apps in the same environment:** 
This does satisfy credential-free Cosmos DB authentication and makes the internal apps inaccessible from outside the environment. However, it does not isolate the internal apps from the public-facing app. Apps in the same Container Apps environment can discover and communicate with one another through app names or FQDNs, and internal ingress is still reachable from every app in that environment. A compromised public API could therefore attempt to reach the internal apps.

- **OPTION 02 — Dapr mutual TLS plus external ingress:** 
Dapr service invocation provides mutual-TLS authentication and encryption between Dapr sidecars, but that is an application/protocol service communication feature, not a substitute for network segmentation. It does not provide credential-free Cosmos DB authorization, and external ingress controls where the public API accepts inbound traffic rather than preventing a compromised API from initiating outbound calls to internal apps.

- **OPTION 03 — Key Vault connection string plus an NSG applied directly to the environment:** 
A Cosmos DB connection string stored and referenced through Key Vault may keep the secret out of ordinary application configuration, but it is still key- or connection-string-based authentication rather than the requested managed-identity/RBAC authentication. In addition, an NSG should be associated with the Container Apps environment's VNet subnet, not treated as a direct application of isolation to a shared environment. Keeping all apps in one environment would still allow internal environment-scoped communication.

## References

1. [Managed identities in Azure Container Apps - Microsoft Learn](https://learn.microsoft.com/azure/container-apps/managed-identity) - Explains system-assigned identities, how they are tied to container apps, and how apps use Microsoft Entra identities to access protected resources.
2. [Connect to Azure Cosmos DB for NoSQL using role-based access control and Microsoft Entra ID - Microsoft Learn](https://learn.microsoft.com/azure/cosmos-db/how-to-setup-rbac) - Explains assigning Microsoft Entra identities data-plane RBAC access to Azure Cosmos DB; use a least-privileged Cosmos DB role and scope the assignment to the required account or database resources.
3. [Ingress in Azure Container Apps - Microsoft Learn](https://learn.microsoft.com/azure/container-apps/ingress-overview) - Defines external and internal ingress and explains that external ingress can publish an app at the environment public endpoint while internal ingress limits direct reachability to apps in the same environment.
4. [Communicate between container apps - Microsoft Learn](https://learn.microsoft.com/azure/container-apps/connect-apps) - Shows that apps in the same environment communicate through built-in service discovery and that internal FQDNs and app names are reachable within that environment.
5. [Networking in an Azure Container Apps environment - Microsoft Learn](https://learn.microsoft.com/azure/container-apps/networking) - Describes external/internal environment networking, VNet integration, accessibility levels, and NSG/UDR integration with Container Apps environments.
6. [Provide a VNet to a Container Apps environment - Microsoft Learn](https://learn.microsoft.com/azure/container-apps/vnet-custom) - Shows how to integrate Container Apps environments with existing VNets and dedicated infrastructure subnets.
7. [Network security groups for Azure Container Apps - Microsoft Learn](https://learn.microsoft.com/azure/container-apps/firewall-integration) - Describes how NSGs secure the inbound and outbound traffic of Container Apps environment subnets and how inbound public traffic behaves for external workload-profile environments.
8. [Azure Container Apps Dapr integration - Microsoft Learn](https://learn.microsoft.com/azure/container-apps/dapr-overview) - Documents Dapr service-to-service invocation and automatic mutual TLS; this secures inter-service Dapr traffic but is not network segmentation.

