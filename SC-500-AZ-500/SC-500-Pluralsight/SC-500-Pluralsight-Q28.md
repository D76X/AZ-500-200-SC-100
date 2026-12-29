[Exam Practice: Cloud and AI Security Engineer Associate (SC-500)](https://app.pluralsight.com/assessment-pe/cloud-and-ai-security-engineer-associate-sc-500/intro)  

Each attempt is randomly generated. Retake the exam to gain confidence.
You have 14 days to complete each attempt before it expires.

---

# Q28

A company has registered several AI agents in Microsoft Entra Agent ID. The agents use their own agent identities to call an internal line-of-business API on an automated schedule. The security team requires access to be blocked automatically whenever Microsoft Entra ID Protection determines that one of these agent identities has reached its highest compromise-risk level. The policy must apply only to the specified agent identities when they access the internal API, without applying to human users. Which configuration meets these requirements?

Select one answer option below.

---

### OPTION 01
Add the agent identities to a security group and assign a user-risk Conditional Access policy that requires multifactor authentication

### OPTION 02
Target the agents' user accounts with Conditional Access, require a compliant network, and configure Agent risk to block High-risk access

### OPTION 03
Create a Conditional Access policy targeting the selected agent identities, select the protected resource, configure the Agent risk condition for High risk, and block access.

### OPTION 04
Create a workload-identity Conditional Access policy for the agents, configure a named location for the corporate network, and block High service-principal risk

# ANSWER

**OPTION 03: Create a Conditional Access policy targeting the selected agent identities, select the protected resource, configure the Agent risk condition for High risk, and block access.**

## Why the selected answer is correct

- The agents authenticate with their own agent identities and call the API on a schedule, with no signed-in human user. This is the **autonomous agent/application-only** access pattern. For this pattern, the access-token subject is the agent identity, so the policy must target **Agents** and select the individual agent identities rather than users or workload identities.

- Microsoft Entra ID Protection determines the agent compromise risk, and the agent identity policy exposes the **Agent risk (Preview)** condition. Configure it for **High** so the policy is enforced when an identity reaches the highest configured risk level.

- The policy includes the internal API's enterprise application as the **target resource**. Conditional Access policies for agent identities protect Microsoft Entra-secured resources; the resource must have an enterprise application (service principal) in the tenant.

- The available access control for an agent identity is **Block**, because there is no interactive user remediation flow. Block denies resource access when the selected agent identity and High Agent risk condition match.

- Selecting only the specified agent identities makes this agent-specific policy apply to those identities and does not make it a human-user policy. Agent identity policies do not apply to human users, and a policy targeting agent identities does not apply to the agent's user account.

## Why each unselected answer is incorrect

- **OPTION 01 — Add the agent identities to a security group and assign a user-risk Conditional Access policy that requires MFA:**
This targets a security group as a user assignment and uses **User risk** plus multifactor authentication, neither of which is the autonomous agent identity policy described in the question. Security-group scoping of agent user accounts is not supported for agent-user policies, and an agent identity is not governed as a human user in this scenario. In addition, agent identities are controlled through Agent risk and Block; interactive MFA is not an available remediation control for agent identities.

- **OPTION 02 — Target the agents' user accounts with Conditional Access, require a compliant network, and configure Agent risk to block High-risk access:**
This assumes the agents use agent **user accounts**. The question states that the agents use their own agent identities for application-only access, so their access-token subject is the agent identity rather than an agent user account. The policy would therefore target the wrong identity type. A compliant network condition is also available for agent user accounts in supported endpoint scenarios and is not needed for this API-access risk requirement.

- **OPTION 04 — Create a workload-identity Conditional Access policy for the agents, configure a named location for the corporate network, and block High service-principal risk:**
This does not use the agent identity assignment and Agent risk condition. Microsoft Entra Agent ID autonomous access is configured as an **Agents** policy, and the risk signal is **Agent risk**, not named-location or general **High service-principal risk**. Named locations and service-principal risk do not provide the question's specific combination of selected agent identities, the internal API resource, and High agent compromise risk.

## References

1. [Secure autonomous agents with Conditional Access - Microsoft Learn](https://learn.microsoft.com/entra/identity/conditional-access/policy-autonomous-agents) - Defines autonomous agents as agents that authenticate with their own agent identity and no signed-in user, and provides the procedure for blocking high-risk agent identities.

2. [Block high-risk agent identities - Microsoft Learn](https://learn.microsoft.com/entra/identity/conditional-access/policy-autonomous-agents#block-high-risk-agent-identities) - Directly documents the policy settings: target Agents, include all or selected agent identities, select the resources, configure Agent risk for High, and use Block.

3. [Target agent identities in Microsoft Entra Conditional Access policies - Microsoft Learn](https://learn.microsoft.com/entra/identity/conditional-access/howto-target-agent-identities) - Explains the **Users, agents or workload identities** assignment, the **Agents** scope, individual agent identity selection, target resources, conditions, and access controls.

4. [Agent identity conditions - Microsoft Learn](https://learn.microsoft.com/entra/identity/conditional-access/howto-target-agent-identities#conditions) - States that the only available condition for agent identities is **Agent risk (Preview)** and that administrators can select High, Medium, and Low risk levels.

5. [Agent identity target resources - Microsoft Learn](https://learn.microsoft.com/entra/identity/conditional-access/howto-target-agent-identities#target-resources) - States that the protected resource must have an enterprise application (service principal) and explains how to select all or specific resources.

6. [Agent identity access controls - Microsoft Learn](https://learn.microsoft.com/entra/identity/conditional-access/howto-target-agent-identities#access-controls) - States that **Block access** is the only available control for agent identities because there is no interactive remediation.

7. [Conditional Access for agents - Microsoft Learn](https://learn.microsoft.com/entra/identity/conditional-access/agent-id) - Distinguishes delegated access, application-only agent identity access, and agent-user access, and explains that policies must match the token subject.

8. [Microsoft Entra ID Protection and risky agents - Microsoft Learn](https://learn.microsoft.com/entra/id-protection/concept-risky-agents) - Explains that Microsoft Entra ID Protection detects anomalous agent behavior and evaluates agent compromise risk.

---