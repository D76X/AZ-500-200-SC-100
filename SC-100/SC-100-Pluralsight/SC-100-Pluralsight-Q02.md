# Exam Practice Microsoft Cybersecurity Architect (SC-100)

[Exam Practice: Microsoft Cybersecurity Architect (SC-100)](https://app.pluralsight.com/assessment-pe/microsoft-cybersecurity-architect-sc-100)  

Each attempt is randomly generated. Retake the exam to gain confidence.
You have 14 days to complete each attempt before it expires.

---

# Q02

A security architect is performing threat modeling for a new Azure-hosted application 
that processes financial transactions. The team needs a structured methodology to 
systematically identify and categorize threats to the application's components 
by evaluating data flows against core security properties, including authenticity, 
integrity, non-repudiation, confidentiality, availability, and authorization. 

Which threat modeling framework provides this component-level classification taxonomy?

Select one answer option below.

### OPTION 01
PASTA

### OPTION 02
DREAD

### OPTION 03
STRIDE

### OPTION 04
MITRE ATT&CK

---

## Answer

**Selected answer: OPTION 03 - STRIDE**

STRIDE is the framework that classifies threats against components and 
data flows using the six threat categories: 

1. Spoofing, 
2. Tampering, 
3. Repudiation, 
4. Information Disclosure, 
5. Denial of Service, and 
6. Elevation of Privilege. 

These categories map directly to the core security properties in the question:

| STRIDE category | Security property violated |
|---|---|
| Spoofing | Authentication/authenticity |
| Tampering | Integrity |
| Repudiation | Non-repudiation |
| Information disclosure | Confidentiality |
| Denial of service | Availability |
| Elevation of privilege | Authorization |

STRIDE is therefore a component-level threat taxonomy: 
a threat model of processes, external entities, data stores, and data flows 
can be examined to determine which of these categories applies. 
Microsoft describes STRIDE as the model it uses in the `Threat Modeling Tool` 
to categorize threats and simplify threat discussions.

---

## Why the other answers are incorrect

- **PASTA (OPTION 01) - incorrect.** PASTA is a risk-centric, attack-simulation methodology with seven stages that connects business objectives, application architecture, and attack scenarios. It does not provide STRIDE's specific six-category component threat taxonomy, although a PASTA process can use other threat classifications.

- **DREAD (OPTION 02) - incorrect.** DREAD is a risk-rating model for assigning a severity score or qualitative rating to a threat. Its Damage, Reproducibility, Exploitability, Affected Users, and Discoverability factors assess risk; DREAD is not a six-category taxonomy for identifying threats by violating core security properties.

- **MITRE ATT&CK (OPTION 04) - incorrect.** ATT&CK is a knowledge base of real-world adversary tactics, techniques, and procedures. It is primarily used to understand and map observed adversary behavior, detect and investigate attacks, and test defenses. It is not the STRIDE classification model for component and data-flow threat categories.

## References

1. [Microsoft Learn - Threats: Microsoft Threat Modeling Tool](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) - defines STRIDE and explains its six categories.
2. [Microsoft Threat Modeling Tool overview](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool) - describes the tool's architecture and data-flow-based threat modeling approach.
3. [Microsoft Learn - Threat Modeling](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-getting-started) - provides guidance on identifying and mitigating application threats.
4. [Microsoft Learn - STRIDE threat modeling](https://learn.microsoft.com/en-us/previous-versions/commerce-server/dd207008(v=msdn.10)) - additional Microsoft guidance on the STRIDE categories.
5. [OWASP - Threat Modeling](https://owasp.org/www-community/Threat_Modeling) - explains threat-modeling approaches and analysis of applications and data flows.
6. [MITRE ATT&CK](https://attack.mitre.org/) - defines ATT&CK as a knowledge base of adversary tactics and techniques.
7. [MITRE ATT&CK FAQ](https://attack.mitre.org/resources/faq/) - distinguishes tactics, techniques, sub-techniques, and procedures.
8. [Threat Modeling Manifesto](https://www.threatmodelingmanifesto.org/) - community guidance on the threat-modeling process.
9. [Threat Modeling: PASTA](https://www.threat-modeling.com/pa.pdf) - PASTA methodology reference.
10. [Microsoft DREAD documentation](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/ff648644(v=pandp.10)) - DREAD risk-rating model reference.
11. [Microsoft Learn - Threat Modeling Tool threats](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats?googsrc=ai-uk) - original Microsoft STRIDE reference used in the study notes below.
12. [Trent - STRIDE Threat Model](https://trent.ai/blog/stride-threat-model/?googsrc=ai-uk) - supplementary STRIDE explanation.
13. [Safeguard - STRIDE Methodology Explained](https://safeguard.sh/resources/blog/stride-methodology-explained?googsrc=ai-uk) - supplementary STRIDE explanation.
14. [Threat-Modeling.com - STRIDE Threat Modeling](https://threat-modeling.com/stride-threat-modeling/?googsrc=ai-uk) - supplementary STRIDE explanation.
15. [B2B Network - STRIDE Threat Modeling](https://b2bnetwork.ai/en/knowledge/threat-modeling-stride?googsrc=ai-uk) - supplementary STRIDE explanation.
16. [Privia Security - STRIDE](https://www.priviasecurity.co.uk/blog/cybersecurity-terms/what-is-the-stride-threat-model/?googsrc=ai-uk) - supplementary STRIDE explanation.
17. [Medium - Understanding the STRIDE Threat Model](https://medium.com/@selvakumarsubramanian/understanding-the-stride-threat-model-a-beginners-guide-a555a7bbb62c?googsrc=ai-uk) - supplementary STRIDE explanation.


Each of these is a well-known cybersecurity threat modeling or adversary behavior framework.

Here is a quick breakdown of what each option represents so you can match it to your question:

- `PASTA (Process for Attack Simulation and Threat Analysis)`: 
A `risk-centric threat modeling methodology` consisting of `seven stages`. 
It aligns business objectives with technical requirements and `simulates attacks` to identify and prioritize threats 
`based on business impact`.

- `DREAD`: 
A `risk assessment and rating model` used `to calculate the severity of a threat` based on five categories: 

1. Damage potential, 
2. Reproducibility, 
3. Exploitability, 
4. Affected users, and 
5. Discoverability

- `STRIDE`: 
A `developer-focused threat classification model` (developed by Microsoft) used to 
identify potential security threats across six categories: 

1. Spoofing, 
2. Tampering, 
3. Repudiation, 
4. Information disclosure, 
5. Denial of service, and 
6. Elevation of privilege

- `MITRE ATT&CK`: 
A `globally accessible knowledge base of adversary tactics, techniques, and procedures` 
(TTPs) `based on real-world observations` of cyberattacks.

---

# What are the differences in the following 6 categories of STRIDE? 

1. Spoofing, 
2. Tampering, 
3. Repudiation, 
4. Information disclosure, 
5. Denial of service, and 
6. Elevation of privilege

The six STRIDE categories differ by the security property they target and 
how an attacker exploits a system. You can explore them in detail through 
`Microsoft Threat Modeling Tool` threats or `Threat-Modeling.com`. 

[1] (https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats?googsrc=ai-uk), 
[2] (https://trent.ai/blog/stride-threat-model/?googsrc=ai-uk), 
[3] (https://safeguard.sh/resources/blog/stride-methodology-explained?googsrc=ai-uk), 
[4] (https://threat-modeling.com/stride-threat-modeling/?googsrc=ai-uk)

## The 6 STRIDE Categories

1. `Spoofing (Violates Authentication)`: 
Pretending to be a legitimate user, service, or component. 
Example: using a stolen password or replaying a captured session token. 

[1] (https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats?googsrc=ai-uk), 
[2] (https://trent.ai/blog/stride-threat-model/?googsrc=ai-uk), 
[3] (https://safeguard.sh/resources/blog/stride-methodology-explained?googsrc=ai-uk), 
[4] (https://www.priviasecurity.co.uk/blog/cybersecurity-terms/what-is-the-stride-threat-model/?googsrc=ai-uk)

2. `Tampering (Violates Integrity)`: 
Unauthorized modification of data or code. 
Example: altering a price in a request or changing database records. 

[1] (https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats?googsrc=ai-uk), 
[2] (https://trent.ai/blog/stride-threat-model/?googsrc=ai-uk), 
[3] (https://safeguard.sh/resources/blog/stride-methodology-explained?googsrc=ai-uk), 
[4] (https://www.priviasecurity.co.uk/blog/cybersecurity-terms/what-is-the-stride-threat-model/?googsrc=ai-uk)

3. `Repudiation (Violates Non-repudiation)`: 
Denying an action when the system lacks proof to show otherwise. 
Example: a user denies placing an order and there are no reliable audit logs or signed receipts. 

[1] (https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats?googsrc=ai-uk), 
[2] (https://trent.ai/blog/stride-threat-model/?googsrc=ai-uk), 
[3] (https://medium.com/@selvakumarsubramanian/understanding-the-stride-threat-model-a-beginners-guide-a555a7bbb62c?googsrc=ai-uk), 
[4] (https://safeguard.sh/resources/blog/stride-methodology-explained?googsrc=ai-uk), 
[5] (https://www.priviasecurity.co.uk/blog/cybersecurity-terms/what-is-the-stride-threat-model/?googsrc=ai-uk)

4. `Information disclosure (Violates Confidentiality)`: 
Exposing sensitive data to unauthorized eyes. 
Example: an API returns restricted fields or traffic is read in transit. 

[1] (https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats?googsrc=ai-uk), 
[2] (https://trent.ai/blog/stride-threat-model/?googsrc=ai-uk), 
[3] (https://safeguard.sh/resources/blog/stride-methodology-explained?googsrc=ai-uk), 
[4] (https://www.priviasecurity.co.uk/blog/cybersecurity-terms/what-is-the-stride-threat-model/?googsrc=ai-uk)

5. `Denial of service (Violates Availability)`: 
Disrupting or degrading service so legitimate users cannot access it. 
Example: flooding a server with traffic or exhausting database connections. 

[1] (https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats?googsrc=ai-uk), 
[2] (https://trent.ai/blog/stride-threat-model/?googsrc=ai-uk), 
[3] (https://medium.com/@selvakumarsubramanian/understanding-the-stride-threat-model-a-beginners-guide-a555a7bbb62c?googsrc=ai-uk), 
[4] (https://safeguard.sh/resources/blog/stride-methodology-explained?googsrc=ai-uk), 
[5] (https://www.priviasecurity.co.uk/blog/cybersecurity-terms/what-is-the-stride-threat-model/?googsrc=ai-uk)

6. `Elevation of privilege (Violates Authorization)`: 
Gaining permissions or access rights beyond what is allowed. 
Example: a standard user reaches an admin endpoint or takes over the system. 

[1] (https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats?googsrc=ai-uk), 
[2] (https://trent.ai/blog/stride-threat-model/?googsrc=ai-uk), 
[3] (https://safeguard.sh/resources/blog/stride-methodology-explained?googsrc=ai-uk), 
[4] (https://www.priviasecurity.co.uk/blog/cybersecurity-terms/what-is-the-stride-threat-model/?googsrc=ai-uk)

## Quick Comparison

Category 

[1] (https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats?googsrc=ai-uk), 
[2] (https://trent.ai/blog/stride-threat-model/?googsrc=ai-uk), 
[3] (https://safeguard.sh/resources/blog/stride-methodology-explained?googsrc=ai-uk)	


| Category | Core Question | Violated Property |
|---|---|---|
| **Spoofing** | Can someone pretend to be someone else? | Authentication |
| **Tampering** | Can data or code be altered? | Integrity |
| **Repudiation** | Can someone deny an action without proof? | Non-repudiation |
| **Information disclosure** | Can unauthorized people see data? | Confidentiality |
| **Denial of service** | Can someone make the system unavailable? | Availability |
| **Elevation of privilege** | Can someone gain higher access rights? | Authorization |

In practice, these categories often chain together—for example, 
information disclosure (leaking a token) can enable spoofing (impersonating that user). 

[1] (https://b2bnetwork.ai/en/knowledge/threat-modeling-stride?googsrc=ai-uk), 
[2] (https://www.priviasecurity.co.uk/blog/cybersecurity-terms/what-is-the-stride-threat-model/?googsrc=ai-uk)

---