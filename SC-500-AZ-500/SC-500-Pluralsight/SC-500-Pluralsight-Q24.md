[Exam Practice: Cloud and AI Security Engineer Associate (SC-500)](https://app.pluralsight.com/assessment-pe/cloud-and-ai-security-engineer-associate-sc-500/intro)  

Each attempt is randomly generated. Retake the exam to gain confidence.
You have 14 days to complete each attempt before it expires.

---

# Q24

You have an Azure Kubernetes Service cluster named AKS1 and an Azure Container Registry named Registry1. 
Registry1 is configured to use ABAC for its data-plane permissions. 
AKS1 must only pull images from Registry1, while a separate managed identity named ID1 must be able to push and pull images. 

Which two actions should you perform?

Select two options below.

---

### OPTION 01
Assign the Container Registry Repository Writer role to ID1 at the Registry1 scope

### OPTION 02
Enable admin user credentials on Registry1 and share them with AKS1 and ID1

### OPTION 03
Assign the AcrPull role to the ID1 managed identity at the Registry1 scope

### OPTION 04
Assign the Container Registry Repository Reader role to the AKS1 kubelet identity at the Registry1 scope

### OPTION 05
Assign the Owner role to the ID1 managed identity at the Registry1 scope

---

# ANSWER

**OPTION 01: Assign the Container Registry Repository Writer role to ID1 at the Registry1 scope**

**OPTION 04: Assign the Container Registry Repository Reader role to the AKS1 kubelet identity at the Registry1 scope**

---

## Why the selected answers are correct

- **OPTION 01 — Container Registry Repository Writer for ID1:** `Container Registry Repository Writer` is the ABAC-enabled data-plane role that provides push and pull permissions for repository content. Assigning it to ID1 at the registry scope gives ID1 push and pull access to Registry1. It also provides the least privilege needed for that workload, unlike privileged roles such as Owner or Contributor. [1][2]

- **OPTION 04 — Container Registry Repository Reader for AKS1's kubelet identity:** `Container Registry Repository Reader` is the pull-only ABAC-enabled role used for registry repository access. AKS nodes use their kubelet identity to pull images, so assigning this role to the kubelet identity grants AKS1 read/pull access without granting image push permission. [1][3]

- `Registry1 is in ABAC-enabled mode`. In this mode, assign the ACR repository roles with optional repository conditions; assigning them without conditions grants registry-wide repository access. Microsoft explicitly recommends `Container Registry Repository Reader` and `Container Registry Repository Writer` in place of the legacy `AcrPull` and `AcrPush` roles. [1]

---

## Why each unselected answer is not correct

- **OPTION 02 — Enable admin user credentials and share them with AKS1 and ID1:** The admin account is a shared registry credential, is not based on managed identities, and provides unnecessary and poorly scoped access. It does not provide the desired least-privilege separation between the AKS pull identity and the ID1 push/pull identity. Microsoft recommends Microsoft Entra RBAC and managed identities instead of shared registry credentials for these scenarios. [3][4]

- **OPTION 03 — Assign AcrPull to ID1:** `AcrPull` is a legacy ACR role. Microsoft states that `AcrPull`, `AcrPush`, and `AcrDelete` are not honored in a registry configured for RBAC Registry + ABAC Repository Permissions. For this ABAC-enabled registry, ID1 needs the ABAC-enabled `Container Registry Repository Writer` role, not AcrPull, because it must both push and pull. [1]

- **OPTION 05 — Assign the Owner role to ID1:** In an ABAC-enabled registry, privileged roles such as Owner and Contributor grant control-plane permissions to manage the registry but do not grant repository data-plane permissions for pushing or pulling images. Owner would also be excessively privileged and could allow assignment and configuration operations unrelated to image access. [1][4]

---

## References

1. [Azure Container Registry ABAC repository permissions](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-rbac-abac-repository-permissions) - explains ABAC registry-wide and repository-scoped permissions, and states that legacy AcrPull/AcrPush/AcrDelete roles are not honored; use Container Registry Repository Reader, Writer, or Contributor instead.
2. [Azure Container Registry built-in roles directory reference](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-rbac-built-in-roles-directory-reference) - provides the permissions for Container Registry Repository Reader and Repository Writer and distinguishes data-plane roles from control-plane and privileged roles.
3. [Integrate Azure Container Registry with Azure Kubernetes Service](https://learn.microsoft.com/en-us/azure/aks/cluster-container-registry-integration) - states that AKS uses the cluster's managed/kubelet identity to pull images and that ABAC-enabled registries require the Container Registry Repository Reader role rather than AcrPull.
4. [Azure Container Registry Entra permissions and role assignments overview](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-rbac-built-in-roles-overview) - describes assigning Microsoft Entra roles to managed identities and scoping image access to one or more registries.

---

# What does ABAC stand for and what are the differences between ABAC and RBAC?

`ABAC stands for Attribute-Based Access Control`, a security authorization model 
that grants or denies access by evaluating attributes (like user traits, resource tags, 
and context such as time or location) rather than relying solely on static roles. 

[1] (https://www.splunk.com/en_us/blog/learn/rbac-vs-abac.html?googsrc=ai-uk), 
[2] (https://www.osohq.com/learn/rbac-vs-abac?googsrc=ai-uk), 
[3] (https://delinea.com/blog/rbac-vs-abac?googsrc=ai-uk), 
[4] (https://www.okta.com/blog/identity-security/attribute-based-access-control-abac/?googsrc=ai-uk)

## Key Differences Between ABAC and RBAC

- How access is decided: 
RBAC (Role-Based Access Control) assigns permissions based on predefined roles (such as Admin, Editor, or Viewer). 
ABAC evaluates rules and boolean/if-then logic across attributes of the user, resource, action, and environment. 

[1] (https://www.imperva.com/learn/data-security/role-based-access-control-rbac/?googsrc=ai-uk), 
[2] (https://www.splunk.com/en_us/blog/learn/rbac-vs-abac.html?googsrc=ai-uk), 
[3] (https://www.osohq.com/learn/rbac-vs-abac?googsrc=ai-uk), 
[4] (https://www.citrix.com/blogs/2022-05/abac-vs-rbac-comparison?googsrc=ai-uk), 
[5] (https://www.ibm.com/think/topics/rbac?googsrc=ai-uk)

- Granularity and context: 
`RBAC is coarser and more static—everyone with a given role gets the same role permissions`. 
`ABAC is fine-grained and context-aware at runtime`, checking things like time of day, device/location, file sensitivity, or project tags. 

[1] (https://learn.microsoft.com/en-us/azure/role-based-access-control/conditions-overview?googsrc=ai-uk), 
[2] (https://www.splunk.com/en_us/blog/learn/rbac-vs-abac.html?googsrc=ai-uk), 
[3] (https://www.osohq.com/learn/rbac-vs-abac?googsrc=ai-uk), 
[4] (https://delinea.com/blog/rbac-vs-abac?googsrc=ai-uk)

- Scalability vs. "role explosion": 
RBAC is straightforward to set up and audit in smaller or stable teams, but 
adding lots of edge-case permissions can cause "role explosion" (hundreds or thousands of overlapping roles). 
`ABAC avoids creating endless roles by changing attributes or policies`, though designing and debugging 
complex policy rules takes more upfront effort and expertise. 

[1] (https://www.splunk.com/en_us/blog/learn/rbac-vs-abac.html?googsrc=ai-uk), 
[2] (https://www.osohq.com/learn/rbac-vs-abac?googsrc=ai-uk), 
[3] (https://www.citrix.com/blogs/2022-05/abac-vs-rbac-comparison?googsrc=ai-uk), 
[4] (https://www.okta.com/identity-101/role-based-access-control-vs-attribute-based-access-control/?googsrc=ai-uk), 
[5] (https://delinea.com/blog/rbac-vs-abac?googsrc=ai-uk)

- Performance and complexity: 
RBAC checks are typically simpler and lighter to run. 
ABAC policy evaluation can be heavier and more complex because it checks multiple attributes and conditions dynamically. 

[1] (https://www.osohq.com/learn/rbac-vs-abac?googsrc=ai-uk), 
[2] (https://www.okta.com/identity-101/role-based-access-control-vs-attribute-based-access-control/?googsrc=ai-uk), 
[3] (https://www.imperva.com/learn/data-security/role-based-access-control-rbac/?googsrc=ai-uk)

## When Each Fits Best

- RBAC: Great for smaller teams or organizations with clear, relatively stable job roles and simpler access needs. 

[1] (https://www.splunk.com/en_us/blog/learn/rbac-vs-abac.html?googsrc=ai-uk), 
[2] (https://www.osohq.com/learn/rbac-vs-abac?googsrc=ai-uk), 
[3] (https://www.citrix.com/blogs/2022-05/abac-vs-rbac-comparison?googsrc=ai-uk)

- ABAC: Better suited for larger, dynamic, or distributed environments needing granular, context-driven rules (such as time-restricted access, sensitive data tags, or compliance requirements). 

[1] (https://www.splunk.com/en_us/blog/learn/rbac-vs-abac.html?googsrc=ai-uk), 
[2] (https://www.citrix.com/blogs/2022-05/abac-vs-rbac-comparison?googsrc=ai-uk), 
[3] (https://www.onelogin.com/learn/rbac-vs-abac/?googsrc=ai-uk), [4] (https://delinea.com/blog/rbac-vs-abac?googsrc=ai-uk)

- Hybrid approach: 
Many setups combine both—using RBAC for broad baseline roles and ABAC conditions for fine-grained exceptions 
or context checks (as seen in cloud platforms and policy engines). For a deeper breakdown, see `Splunk's RBAC vs. ABAC` comparison or Microsoft's Azure ABAC overview. 

[1] (https://www.splunk.com/en_us/blog/learn/rbac-vs-abac.html?googsrc=ai-uk), 
[2] (https://www.okta.com/identity-101/role-based-access-control-vs-attribute-based-access-control/?googsrc=ai-uk), 
[3] (https://learn.microsoft.com/en-us/azure/role-based-access-control/conditions-overview?googsrc=ai-uk), 
[4] (https://www.wiz.io/academy/cloud-security/abac-vs-rbac?googsrc=ai-uk)

---