[Exam: Designing Microsoft Azure Infrastructure Solutions (AZ-305)](https://app.pluralsight.com/assessment-pe/designing-microsoft-azure-infrastructure-solutions-az-305/exam)

Each attempt is randomly generated. Retake the exam to gain confidence.

---

# Q06

A company needs to deploy a new public-facing web application. 
The development team uses .NET and wants a Platform-as-a-Service (PaaS) solution 
that manages the underlying operating system, handles automatic scaling, and offers 
integrated deployment slots for testing. 

What Azure service should you recommend for this solution?

Select one answer option below.

### OPTION 01
Azure Kubernetes Service

### OPTION 02
Azure App Service

### OPTION 03
Azure Functions

### OPTION 04
Azure Virtual Machines

---
**Answer and Explanation:**

**Correct Answer: Azure App Service**

**Explanation:**
Azure App Service is the recommended service because it is a pure Platform-as-a-Service (PaaS) 
offering that perfectly matches all the requirements. It abstracts away the underlying OS management 
(PaaS benefit), automatically handles scaling (auto-scaling feature), and natively supports deployment slots. 
Deployment slots allow the team to stage and test the application in a parallel environment before swapping 
traffic over, ensuring zero downtime and mitigating risk for public-facing applications. Furthermore, it has robust, first-class support for .NET development.

**Why the other options are incorrect:**

*   **Azure Kubernetes Service (AKS):** While AKS provides robust features and can handle scaling and complex deployments (CaaS), it is generally considered container orchestration and is closer to Infrastructure-as-a-Service (IaaS) than the simplicity of App Service. It requires significantly more setup and operational overhead compared to App Service, and the built-in slot management is less straightforward for simple web apps.
*   **Azure Functions:** Azure Functions is a Function-as-a-Service (FaaS). It is best suited for small, single-purpose, event-driven computations (e.g., processing a file upload or handling a queue message), not for hosting a full, complex, public-facing web application that requires integrated deployment slots for complete testing.
*   **Azure Virtual Machines (VMs):** VMs provide Infrastructure-as-a-Service (IaaS). This requires the team to manage the entire operating system, patching, networking, and runtime environment, which directly contradicts the requirement for a PaaS solution that "manages the underlying operating system." Scaling requires setting up complex Scale Sets, which is operationally heavier than App Service's native features.

**References:**
*   **PaaS Definition:** App Service is the quintessential PaaS offering for web applications.
*   **Deployment Slots:** App Service's built-in deployment slots are a key feature for phased, zero-downtime rollouts in public-facing web applications.
*   **.NET Support:** App Service provides optimized hosting plans specifically for .NET frameworks.

Each attempt is randomly generated. Retake the exam to gain confidence.
You have 14 days to complete each attempt before it expires.

---

# Q06

A company needs to deploy a new public-facing web application. The development team uses .NET and wants a Platform-as-a-Service (PaaS) solution that manages the underlying operating system, handles automatic scaling, and offers integrated deployment slots for testing. What Azure service should you recommend for this solution?

Select one answer option below.

### OPTION 01
Azure Kubernetes Service

### OPTION 02
Azure App Service

### OPTION 03
Azure Functions

### OPTION 04
Azure Virtual Machines

---