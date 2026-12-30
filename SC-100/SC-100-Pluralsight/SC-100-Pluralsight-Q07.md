# Exam Practice Microsoft Cybersecurity Architect (SC-100)

[Exam Practice: Microsoft Cybersecurity Architect (SC-100)](https://app.pluralsight.com/assessment-pe/microsoft-cybersecurity-architect-sc-100)  

Each attempt is randomly generated. Retake the exam to gain confidence.
You have 14 days to complete each attempt before it expires.

---

# Q07

An organization wants to protect a web application hosted in an Azure Virtual Network from OWASP Top 10 threats, 
such as SQL injection and cross-site scripting. The solution must provide regional Layer 7 web traffic inspection 
and load balancing within a dedicated virtual network subnet. 

Which Azure service satisfies this requirement?

Select one answer option below.

***

**Correct Answer: OPTION 04: Azure Web Application Firewall (WAF) deployed on Azure Application Gateway**

**Explanation:**

`Azure Application Gateway is a Layer 7 (HTTP/HTTPS) REGIONAL load balancer` that can be deployed directly 
into a dedicated subnet within an Azure Virtual Network (VNet). 
`By associating an Azure Web Application Firewall (WAF) policy with the Application Gateway`, 
you achieve all the specified requirements:

1. **OWASP Protection:** 
The WAF provides robust, managed protection against common web vulnerabilities, including 
SQL Injection and Cross-Site Scripting (OWASP Top 10).

2. **Layer 7 Inspection:** 
It `operates at Layer 7, inspecting the content of HTTP traffic`, which `is necessary to identify application-level threats`.

3. **Load Balancing:** Application Gateway is fundamentally a load balancer.

4. **VNet Placement:** 
Crucially, the entire component (Application Gateway + WAF) is contained and operates *within* 
the customer's dedicated VNet subnet, matching the specific constraint given in the prompt.

---

**Why other options are incorrect:**

* **OPTION 01:** Microsoft Defender for App Service is designed for the App Service managed environment, 
which does not satisfy the requirement of controlling the load balancing and inspection *within* a pre-existing, 
designated VNet subnet structure.

* **OPTION 02:** `Azure Firewall Premium excels at network-level protection (L3/L4) and IDPS`, but 
while it has some application-layer capabilities, it is not the primary, dedicated Web Application Firewall service 
required to specifically block OWASP Top 10 L7 web threats.

* **OPTION 03:** Azure Front Door is a global, external entry point that provides global load balancing and WAF. 
However, the prompt explicitly requires the protection and load balancing to happen *within* the application's 
dedicated VNet subnet, a boundary that Front Door typically crosses over.

**References:**
The combination of Application Gateway and WAF is the architectural best practice within a VNet for applying L7 WAF protection and load balancing to an existing, IP-defined subnet.

---