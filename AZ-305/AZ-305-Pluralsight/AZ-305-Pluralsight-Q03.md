[Exam: Designing Microsoft Azure Infrastructure Solutions (AZ-305)](https://app.pluralsight.com/assessment-pe/designing-microsoft-azure-infrastructure-solutions-az-305/exam)

Each attempt is randomly generated. Retake the exam to gain confidence.
You have 14 days to complete each attempt before it expires.

---

# Q03

When an Azure Policy is assigned, what does the scope of the assignment define?

Select one answer option below.

### OPTION 01
The management group, subscription, or resource group where the policy will be enforced

### OPTION 02
The specific resource types (such as virtual machines, storage accounts) that the policy will evaluate

### OPTION 03
The set of users or groups that the policy applies to

### OPTION 04
The time period during which the policy is active

---

## Answer

**OPTION 01: The management group, subscription, or resource group where the policy will be enforced**

### Why the selected answer is correct

The scope of a policy assignment defines the part of the Azure Resource Manager resource hierarchy that the assignment includes and evaluates for compliance. This scope can be a management group, subscription, resource group, or, in some cases, an individual resource.

Microsoft documentation describes assignment scope as determining which resource hierarchy or individual resource receives the policy definition. A policy assignment can also use `notScopes` to exclude specific resource hierarchies or resources from evaluation. Therefore, OPTION 01 accurately identifies the assignment's scope.

---

### Why each unselected answer is incorrect

- **OPTION 02 - The specific resource types that the policy will evaluate:** 
Resource types are determined by the policy definition, typically in its `policyRule` and `if`/`allOf` or `not` conditions. Scope determines where the definition is applied; it does not, by itself, choose which resource types appear in a policy rule.

- **OPTION 03 - The set of users or groups that the policy applies to:** 
Azure Policy does not assign policies to users or groups. 
Identity and access control are handled by Azure role-based access control (RBAC). 
The assignment scope identifies resource locations, while policy assignment permissions 
determine who can create or manage the assignment.

- **OPTION 04 - The time period during which the policy is active:** 
Azure Policy assignments do not normally use scope to define an active time period. 
Scope controls inclusion and exclusion of resources in the Resource Manager hierarchy. 
Time-bound scenarios can be handled with policy exemptions that have an optional expiration date, 
but that is distinct from the assignment scope.

### References

1. [Understand scope in Azure Policy](https://learn.microsoft.com/azure/governance/policy/concepts/scope) - Explains inclusion and exclusion scopes for Azure Policy assignments and which resource hierarchies are evaluated or excluded.
2. [Azure Policy assignment structure](https://learn.microsoft.com/azure/governance/policy/concepts/assignment-structure) - Describes policy assignments as defining which resources are evaluated and showing assignment properties such as scope and parameters.
3. [Azure Policy definition structure](https://learn.microsoft.com/azure/governance/policy/concepts/definition-structure) - Documents policy-rule conditions that determine the resources and resource types affected by a policy.
4. [Azure Resource Manager resource scope](https://learn.microsoft.com/azure/azure-resource-manager/management/overview#understand-scope) - Defines Resource Manager scope levels such as management groups, subscriptions, resource groups, and resources.
5. [Azure Policy assignment exclusions and exemptions](https://learn.microsoft.com/azure/governance/policy/concepts/exemption-structure) - Explains that exemptions make resources exempt from evaluation and can include an expiration time.

---