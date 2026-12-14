[Exam Practice: Cloud and AI Security Engineer Associate (SC-500)](https://app.pluralsight.com/assessment-pe/cloud-and-ai-security-engineer-associate-sc-500/intro)  

Each attempt is randomly generated. Retake the exam to gain confidence.
You have 14 days to complete each attempt before it expires.

---

# Q21

You have two virtual machines named VM1 and VM2, each with a system-assigned managed identity enabled, 
and a storage account named storage1 that has public network access enabled. You need to grant VM1 and VM2 
access to blobs in storage1 while minimizing administrative effort and following the principle of least privilege. 

What should you do?

Select one answer option below.

### OPTION 01
Assign the Storage Blob Data Reader role to each VM's managed identity directly at the storage account scope

### OPTION 02
Assign the Storage Blob Data Reader role to both managed identities at the subscription scope

### OPTION 03
Generate a shared access signature (SAS) token for storage1 and configure it in each VM's application settings

### OPTION 04
Create an access policy on storage1 that grants read permissions to each VM's managed identity

---

## Summary

- **Storage Blob Data Reader:** 
Grants read-only access to Blob Storage data, including reading blobs and listing containers and blobs.

- **Storage-account scope:** 
Limits the role assignment to `storage1`, rather than every storage account below a resource group or subscription.

- **System-assigned managed identities:** 
VM1 and VM2 authenticate with Microsoft Entra ID by using identities whose lifecycle is tied to their respective VMs.

- **Public network access:** 
Allows network connectivity, but it does not grant Blob Storage data authorization. 
Azure RBAC is still required for Microsoft Entra ID authorization. [^authorize]

---

## Answer

**Correct answer: OPTION 01 — Assign the Storage Blob Data Reader role to each VM's managed identity directly at the storage account scope**

The VMs already have system-assigned managed identities. 
Azure RBAC lets those identities act as security principals: 
each identity obtains a Microsoft Entra OAuth 2.0 token, and Blob Storage uses its 
role assignment to authorize the request.[^role-assignment][^authorize]

Assigning **Storage Blob Data Reader** at the **storage account** scope gives 
the required read/list data-plane permissions for `storage1` without granting 
access to unrelated storage accounts. It avoids storing a credential or SAS token 
in VM application settings. 

Managed identities remove the need for applications to manage credentials; 
Azure handles identity and credential lifecycle.[^managed-identity][^storage-roles]

This approach is also practical with least privilege: 
VM1 and VM2 receive read-only access only to blob data under `storage1`, 
and neither receives write or delete permissions from this role.

### Why the other options are incorrect

- **OPTION 02 — Assign the Storage Blob Data Reader role to both managed identities at the subscription scope:** 
A role assignment at subscription scope is inherited by every resource under the subscription. 
That would grant read access to every storage account in the subscription, including existing 
and future accounts, which is broader than necessary and violates least privilege.[^scope][^storage-roles]

- **OPTION 03 — Generate a SAS token for `storage1` and configure it in each VM's application settings:** 
A SAS is a URI-based delegated credential that grants specified access for a specified period. 
It does not authorize a managed identity through Azure RBAC. Putting SAS credentials in application 
settings introduces secret storage, distribution, expiration, rotation, and revocation concerns. 
Microsoft recommends Microsoft Entra ID and managed identities for Azure-hosted applications whenever possible.
[^sas][^authorize][^managed-identity]

- **OPTION 04 — Create an access policy on `storage1` that grants read permissions to each VM's managed identity:** 
`Azure Storage stored access policies do not associate read permissions with a managed identity`. 
`Azure Storage stored access policies define constraints for service SAS tokens associated with a blob container`. 
Managed identities are authorized through Microsoft Entra ID and Azure RBAC role assignments instead.
[^sas][^role-assignment]

### References

[^authorize]: [Authorize access to Azure Blob Storage by using Microsoft Entra ID](https://learn.microsoft.com/en-us/azure/storage/blobs/authorize-access-azure-active-directory) — explains Microsoft Entra authentication, OAuth tokens, managed identities, and Azure RBAC authorization for blob data.

[^managed-identity]: [Managed identities for Azure resources](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview) — explains system-assigned identities, VM identity lifecycles, automatic credential management, and authorization of Azure resource identities.

[^role-assignment]: [Steps to assign an Azure role](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments-steps) — explains role assignments to users, groups, service principals, and managed identities at a selected scope.

[^scope]: [Understand scope for Azure RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview) — explains management group, subscription, resource group, and resource inheritance and scope boundaries.

[^storage-roles]: [Azure built-in roles for Storage](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/storage#storage-blob-data-reader) — lists **Storage Blob Data Reader** and describes its read-only Blob Storage data permissions.

[^sas]: [Grant limited access to Blob Storage with shared access signatures](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview) — explains SAS types, granular access and expiry, and stored access policies for service SAS constraints.
