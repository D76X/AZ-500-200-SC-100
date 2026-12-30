[Exam Practice: Cloud and AI Security Engineer Associate (SC-500)](https://app.pluralsight.com/assessment-pe/cloud-and-ai-security-engineer-associate-sc-500/intro)  

Each attempt is randomly generated. Retake the exam to gain confidence.
You have 14 days to complete each attempt before it expires.

---

# Q29

An organization wants to assess the security configuration of its Azure SQL Databases 
and identify potential vulnerabilities such as missing security controls, excessive permissions, 
and insecure configurations. 

Which Microsoft Defender for Databases component provides periodic scans and a remediation report for this purpose?

Select one answer option below.

---

### OPTION 01
SQL Vulnerability Assessment

### OPTION 02
Advanced Threat Protection

### OPTION 03
Microsoft Defender for Cloud secure score

---

# Answer by Gemma 4

## Answer and Explanation

**Correct Answer:** OPTION 01: SQL Vulnerability Assessment

**Explanation:**
SQL Vulnerability Assessment is the specific Microsoft Defender for Databases component 
designed to perform periodic scans on Azure SQL Databases. Its primary function is to 
evaluate the security posture of the database by identifying `missing security controls`, 
`excessive permissions, and known insecure configurations`, and 
`it provides a detailed remediation report for each vulnerability found`.

---

**Why other options are incorrect:**

*   **OPTION 02: Advanced Threat Protection:** 
This service focuses on detecting active, sophisticated threats (e.g., misuse of credentials, unusual data access) 
by monitoring query patterns and activity, rather than performing periodic, passive configuration audits.

*   **OPTION 03: Microsoft Defender for Cloud secure score:** 
While Defender for Cloud aggregates security recommendations for *all* Azure resources, 
including SQL databases, the secure score is a holistic measure across the subscription. 
SQL Vulnerability Assessment is the dedicated, deep-dive scanning tool specifically for 
the internal configuration health of the SQL database itself.

*   **OPTION 04: Azure SQL Auditing:** 
Auditing is a logging mechanism. It records *what happened* who accessed what, when, and 
what action was taken, for compliance and investigation purposes. It does not proactively 
scan for potential configuration weaknesses or insecure settings.

**References:**
The role and function of SQL Vulnerability Assessment are detailed in the Microsoft Defender for Cloud 
documentation for Azure SQL Databases, confirming its purpose as an automated security configuration assessment tool.

