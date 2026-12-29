# Exam Practice Microsoft Cybersecurity Architect (SC-100)

[Exam Practice: Microsoft Cybersecurity Architect (SC-100)](https://app.pluralsight.com/assessment-pe/microsoft-cybersecurity-architect-sc-100)  

Each attempt is randomly generated. Retake the exam to gain confidence.
You have 14 days to complete each attempt before it expires.

---

# Q06

A financial services organization must comply with PCI DSS requirements 
for cardholder data protection. The security team is designing controls 
for Azure SQL databases that store cardholder data. 

Which two Azure SQL security features directly address the requirement to 
cryptographically protect stored cardholder data?

Select two options below.

### OPTION 01
Azure SQL Auditing configured to write database access logs to an Azure Storage account for retention and review

### OPTION 02
Azure SQL Dynamic Data Masking configured to mask PAN columns so that non-privileged users see only the last four digits of the card number

### OPTION 03
Azure SQL Always Encrypted with column-level encryption for primary account number (PAN) columns

### OPTION 04
Transparent Data Encryption (TDE) with customer-managed keys stored in Azure Key Vault

---

# Answer

**Selected answers: OPTION 03 and OPTION 04**

## Why each selected answer is correct

### OPTION 03 - Correct

Azure SQL Always Encrypted is a column-level encryption feature designed to protect sensitive data such as credit card numbers. The database client encrypts PAN values before they are sent to the Database Engine. The encryption key remains outside the database system, and the Database Engine does not have access to it in plaintext.

This protects the stored PAN even from authorized database users or database administrators who should not see the plaintext values. It is therefore the application-level cryptographic control for cardholder data in selected columns.

### OPTION 04 - Correct

Transparent Data Encryption (TDE) cryptographically protects data at rest in the database, backups, and transaction log files. TDE encrypts and decrypts database storage transparently and does not require application changes.

Using a customer-managed TDE protector stored in Azure Key Vault provides the database-encryption key with externally managed customer key control. The customer can control key access and rotation, audit key-vault activity, and revoke access to make the database inaccessible. This cryptographically protects the entire database, including PAN values stored in the database.

---

## Why each unselected answer is not correct

### OPTION 01 - Not selected

Azure SQL Auditing records database events and writes an audit trail to a storage account or another configured destination. It supports compliance monitoring and investigation, but it does not encrypt or cryptographically protect the PAN values already stored in the database. Auditing and encryption are complementary controls, not substitutes for one another.

### OPTION 02 - Not selected

Dynamic Data Masking changes the data returned to non-privileged query users. For example, a PAN column can show only the last four digits. It does not change or encrypt the underlying stored value, and privileged users or users with the UNMASK permission can view the original data. It is primarily a disclosure-control feature, not a cryptographic storage-protection feature.

## References

- [Always Encrypted](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-database-engine) - describes client-side column encryption, protected sensitive data such as credit card numbers, external key storage, and the separation of key access from database administration.
- [Always Encrypted with Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/always-encrypted-azure-key-vault-configure) - describes configuring Azure SQL Database column encryption with keys protected by Azure Key Vault.
- [Transparent data encryption for Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/transparent-data-encryption-tde-overview) - explains real-time encryption of data at rest, including database files, backups, and transaction logs.
- [TDE customer-managed key overview](https://learn.microsoft.com/en-us/azure/azure-sql/database/transparent-data-encryption-byok-overview) - describes Azure SQL TDE protectors stored and managed in Azure Key Vault or Azure Managed HSM.
- [Dynamic data masking](https://learn.microsoft.com/en-us/sql/relational-databases/security/dynamic-data-masking) - states that masking limits query-result exposure, does not change the data in the database, and is complementary to encryption.
- [Azure SQL Database auditing overview](https://learn.microsoft.com/en-us/azure/azure-sql/database/auditing-overview) - explains audit retention and monitoring; auditing tracks database events and does not itself encrypt stored PAN values.
- [PCI DSS](https://www.pcisecuritystandards.org/standards/pci-dss/) - official PCI Data Security Standard requirements for protecting cardholder data and related cryptographic key management.

---

# How does Azure SQL Always Encrypted  work?

Azure SQL Always Encrypted is a client-side encryption feature that keeps sensitive column data 
encrypted at rest, in transit, and in memory so that database administrators and cloud operators 
can never view it in plaintext. 

[1] (https://azure.microsoft.com/en-us/blog/transparent-data-encryption-or-always-encrypted/?googsrc=ai-uk), 
[2] (https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/overview-of-key-management-for-always-encrypted?view=sql-server-ver17&googsrc=ai-uk), 
[3] (https://www.starwindsoftware.com/blog/sql-server-always-encrypted-feature-explained/?googsrc=ai-uk)

`Unlike Transparent Data Encryption (TDE)—where the database engine encrypts and decrypts data on the server`—
`Always Encrypted shifts all cryptographic work to an Always Encrypted-enabled client driver inside your application`. 

[1] (https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-client-development?view=sql-server-ver17&googsrc=ai-uk), 
[2] (https://azure.microsoft.com/en-us/blog/transparent-data-encryption-or-always-encrypted/?googsrc=ai-uk)

## How the Key Hierarchy Works

Always Encrypted separates data owners from data managers using a two-tier key architecture: 

[1] (https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/overview-of-key-management-for-always-encrypted?view=sql-server-ver17&googsrc=ai-uk), 
[2] (https://www.starwindsoftware.com/blog/sql-server-always-encrypted-feature-explained/?googsrc=ai-uk)

- `Column Encryption Key (CEK)`. 
This key encrypts the actual data inside specific database columns. 
An encrypted copy of the CEK is stored in the database's system metadata, never in plaintext.

- `Column Master Key (CMK)`. 
This key-protecting key encrypts the CEK. 
`The CMK never enters Azure SQL`; it stays in an external trusted key store—such as 

    - Azure Key Vault, 
    - a hardware security module (HSM), or 
    - the Windows Certificate Store

—while Azure SQL only stores metadata pointing to its location. 

[1] (https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-database-engine?view=sql-server-ver17&googsrc=ai-uk), 
[2] (https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/overview-of-key-management-for-always-encrypted?view=sql-server-ver17&googsrc=ai-uk)

## Step-by-Step Query Execution Flow

When your application runs a parameterised query (such as `SELECT * FROM Customers WHERE SSN = @ssn`), 
the client driver intercepts and handles the encryption transparently: 

[1] (https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-tutorial-getting-started?view=sql-server-ver17&googsrc=ai-uk), 
[2] (https://www.youtube.com/watch?v=rSUZBst7YcA&googsrc=ai-uk), 
[3] (https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-client-development?view=sql-server-ver17&googsrc=ai-uk)

1. Metadata and Key Retrieval. 
The driver asks Azure SQL which columns are encrypted, retrieves the encrypted CEK and the CMK location 
from the database metadata, and reaches out to your external key store (e.g., Azure Key Vault) to decrypt 
the CEK. 

[1] (https://www.linkedin.com/pulse/sql-server-always-encrypted-complete-technical-deep-dive-naushahi-mgbze?googsrc=ai-uk)

2. Parameter Encryption. 
Before the query leaves the application, the driver encrypts the `@ssn` parameter using the decrypted CEK 
and sends only ciphertext to Azure SQL. 

[1] (https://www.youtube.com/watch?v=rSUZBst7YcA&googsrc=ai-uk), 
[2] (https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-client-development?view=sql-server-ver17&googsrc=ai-uk)

3. Server-Side Processing. 
Azure SQL executes the query directly against the encrypted ciphertext without ever decrypting 
the data or seeing the plaintext keys. 

[1] (https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-database-engine?view=sql-server-ver17&googsrc=ai-uk), 
[2] (https://www.youtube.com/watch?v=rSUZBst7YcA&googsrc=ai-uk)

4. Result Decryption. 
Azure SQL returns the matching encrypted rows to the application, and the client driver automatically 
decrypts the columns before handing the plaintext values to your code. 

[1] (https://www.youtube.com/watch?v=rSUZBst7YcA&googsrc=ai-uk), 
[2] (https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-client-development?view=sql-server-ver17&googsrc=ai-uk)

## Deterministic vs. Randomised Encryption

When configuring an encrypted column, you choose between two encryption types 
based on how you need to query the data: 

[1] (https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-tutorial-getting-started?view=sql-server-ver17&googsrc=ai-uk), 
[2] (https://medium.com/@arjunsabyasachi25/always-encrypted-in-sql-server-protecting-sensitive-columns-end-to-end-4954f9211ba7?googsrc=ai-uk)

# Deterministic vs. Randomised EncryptionExport to Sheets

| **Feature** | **Deterministic Encryption** | **Randomised Encryption** |
|---|---|---|
| **Ciphertext Output** | Always generates the exact same ciphertext for a given plaintext value. | Generates a unique, unpredictable ciphertext every time, even for identical values. |
| **Security Level** | **Moderate.** Vulnerable to frequency analysis if a column has few unique values (e.g., `True`/`False`). | **Highest.** Prevents attackers from inferring patterns or matching duplicate values. |
| **Supported Operations** | Equality lookups (`=`), joins, `GROUP BY`, and indexing. | Standard retrieval only—unless paired with **Secure Enclaves**. |


---

# Extending Queries with Secure Enclaves

Standard Always Encrypted cannot run range queries (>, <, BETWEEN) or pattern matching (LIKE) 
because the database engine cannot read the ciphertext. 

[1] (https://www.c-sharpcorner.com/article/protecting-sensitive-sql-server-data-with-always-encrypted-and-secure-enclaves?googsrc=ai-uk), 
[2] (https://www.youtube.com/watch?v=rSUZBst7YcA&googsrc=ai-uk), 
[3] (https://medium.com/@arjunsabyasachi25/always-encrypted-in-sql-server-protecting-sensitive-columns-end-to-end-4954f9211ba7?googsrc=ai-uk)

`To solve this, Always Encrypted with Secure Enclaves` creates a hardware- or virtualisation-protected 
memory region (such as Virtualisation-Based Security [VBS] enclaves in Azure SQL) inside the database 
engine process. The client driver securely passes the CEK directly into this isolated enclave, allowing 
SQL Server to temporarily decrypt randomised columns inside the protected memory box, evaluate rich 
queries like LIKE or BETWEEN, and return results without ever exposing plaintext data to the host OS or DBAs. 

[1] (https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-enclaves?view=sql-server-ver17&googsrc=ai-uk), 
[2] (https://www.youtube.com/watch?v=bAIo5iHNGXM&googsrc=ai-uk), 
[3] (https://www.c-sharpcorner.com/article/protecting-sensitive-sql-server-data-with-always-encrypted-and-secure-enclaves?googsrc=ai-uk), 
[4] (https://medium.com/@arjunsabyasachi25/always-encrypted-in-sql-server-protecting-sensitive-columns-end-to-end-4954f9211ba7?googsrc=ai-uk)

---

# Transparent Data Encryption (TDE)

Transparent Data Encryption (TDE) encrypts database files, backups, and transaction logs 
at rest in real time without requiring changes to your applications. 

For a general overview, see the Transparent data encryption entry on Wikipedia. 

[1] (https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/transparent-data-encryption?view=sql-server-ver17&googsrc=ai-uk), 
[2] (https://en.wikipedia.org/wiki/Transparent_data_encryption?googsrc=ai-uk), 
[3] (https://learn.microsoft.com/en-us/azure/azure-sql/database/transparent-data-encryption-tde-overview?view=azuresql&googsrc=ai-uk), 
[4] (https://dbvisit.com/blog/what-is-oracle-transparent-data-encryption-tde?googsrc=ai-uk)

## How It Works

- On-the-fly I/O: 
The database engine encrypts pages before writing them to disk and decrypts them 
when reading them into memory for authorized queries.

- Key hierarchy: 
TDE typically uses a two-tier key setup—a data/database encryption key stored with 
the database, protected by a master key or certificate (which may be managed externally 
in a wallet, KMS, or HSM).

- What it covers: 
Data files/tablespaces, backups, and transaction/redo logs (and in some implementations, 
temporary or system spaces). 

[1] (https://en.wikipedia.org/wiki/Transparent_data_encryption?googsrc=ai-uk), 
[2] (https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/transparent-data-encryption?view=sql-server-ver17&googsrc=ai-uk), 
[3] (https://learn.microsoft.com/en-us/azure/azure-sql/database/transparent-data-encryption-tde-overview?view=azuresql&googsrc=ai-uk), 
[4] (https://docs.oracle.com/en/database/oracle/oracle-database/19/asoag/introduction-to-transparent-data-encryption.html?googsrc=ai-uk), 
[5] (https://www.mysql.com/products/enterprise/tde.html?googsrc=ai-uk), 
[6] (https://dbvisit.com/blog/what-is-oracle-transparent-data-encryption-tde?googsrc=ai-uk)

## What TDE Does Not Protect

- Data in transit: Still requires TLS/network encryption.
- Data in use / privileged access: 
Authorized users or compromised sessions with valid database access still see decrypted data. 

[1] (https://dbvisit.com/blog/what-is-oracle-transparent-data-encryption-tde?googsrc=ai-uk), 
[2] (https://en.wikipedia.org/wiki/Transparent_data_encryption?googsrc=ai-uk), 
[3] (https://www.hashicorp.com/en/blog/transparent-data-encryption-in-the-modern-datacenter?googsrc=ai-uk)

## Common Implementations & Operational Notes

- SQL Server & Azure SQL: 
Uses AES/3DES and runs an encryption scan when toggled; see the SQL Server Transparent Data Encryption
documentation and the Azure SQL Transparent Data Encryption overview. 

[1] (https://learn.microsoft.com/en-us/azure/azure-sql/database/transparent-data-encryption-tde-overview?view=azuresql&googsrc=ai-uk), 
[2] (https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/transparent-data-encryption?view=sql-server-ver17&googsrc=ai-uk)

- Oracle & MySQL: 
Support tablespace/file-level TDE with wallets or external key managers (such as KMIP or cloud KMS). 

[1] (https://docs.oracle.com/en/database/oracle/oracle-database/19/asoag/introduction-to-transparent-data-encryption.html?googsrc=ai-uk), 
[2] (https://www.mysql.com/products/enterprise/tde.html?googsrc=ai-uk), [3] (https://dbvisit.com/blog/what-is-oracle-transparent-data-encryption-tde?googsrc=ai-uk)

- Trade-offs & compliance: 
Helps satisfy at-rest requirements (such as GDPR, HIPAA, and PCI DSS), but adds CPU/I/O overhead, 
key-management/backup-recovery complexity, and can affect features like instant file initialization 
or backup compression depending on the platform. (In the EU/EEA—including Italy—GDPR treats encryption 
as a safeguard, not a blanket exemption from breach rules or access controls.) 

[1] (https://www.percona.com/blog/transparent-data-encryption-tde/?googsrc=ai-uk), 
[2] (https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/transparent-data-encryption?view=sql-server-ver17&googsrc=ai-uk), 
[3] (https://en.wikipedia.org/wiki/Transparent_data_encryption?googsrc=ai-uk), 
[4] (https://dbvisit.com/blog/what-is-oracle-transparent-data-encryption-tde?googsrc=ai-uk)

---

# What are Secure Enclaves?

Secure Enclaves are isolated, protected regions of memory inside a computer's processor 
or operating system that shield sensitive data and code from everything outside—including administrators, 
the host OS, and malware.

`In the context of Azure SQL Always Encrypted`, a secure enclave acts like a locked "black box" 
inside the database engine. It allows Azure SQL to perform complex operations (like LIKE, BETWEEN, 
and in-place encryption) on encrypted data without ever exposing the plaintext values to database 
administrators or cloud operators.

## How They Work in Azure SQL

Normally, Azure SQL never sees your encryption keys, which restricts you to basic equality checks (=) 
on deterministic columns. 

Secure enclaves bridge that gap safely:

1. Attestation (Proof of Trust). 
Before sending any keys, your client application verifies through an attestation service (like Microsoft Azure Attestation) that the enclave is genuine, untampered, and running on trusted hardware.

2. Secure Key Transfer. Once verified, the client driver establishes an encrypted channel directly into the enclave and passes the Column Encryption Key (CEK) inside.
3. In-Enclave Processing. The database engine delegates the query evaluation to the enclave. Inside this protected memory space, the enclave decrypts the data, runs the comparison or sorting logic, and passes only the encrypted result or boolean match back out to the main database engine.
4. Zero Exposure. Neither the surrounding SQL Server process, the Windows/Linux host OS, nor a sysadmin inspecting memory dumps can read what happens inside the enclave.

Types of Enclaves in Azure SQL

Azure SQL supports two main underlying technologies to create these isolated memory boundaries:
• Virtualization-Based Security (VBS) Enclaves. Software-defined enclaves isolated by the hypervisor (Hyper-V). They are widely available across standard Azure SQL Database tiers without requiring specialized hardware.
• Intel Software Guard Extensions (SGX) Enclaves. Hardware-level enclaves built directly into Intel Xeon processors, encrypting the enclave's memory directly on the CPU package. (Available on specific DC-series hardware configurations in Azure SQL).

Key Benefits Beyond Querying

Aside from unlocking rich queries (>, <, LIKE) on randomised encryption columns, secure enclaves solve a major operational headache: in-place cryptographic operations. Without an enclave, encrypting an existing column or rotating keys requires pulling all the data out to a client machine, encrypting it, and pushing it back. With an enclave, SQL Server performs the encryption and key rotation directly inside the database safely.
If you are evaluating secure enclaves for your architecture, let me know:
• Whether you are using Azure SQL Database or Azure SQL Managed Instance
• Your current pricing/hardware tier (e.g., General Purpose, Business Critical, vCore vs. DTU)
I can help you check enclave compatibility and configuration steps.

---

# Microsoft Azure Attestation

[Microsoft Azure Attestation](https://learn.microsoft.com/en-us/azure/attestation/overview)

[Episode How to use Azure confidential VM guest attestation - Video](https://learn.microsoft.com/en-us/shows/inside-azure-for-it/how-to-use-azure-confidential-vm-guest-attestation)  

[Guest attestation for confidential VMs on Azure Local](https://learn.microsoft.com/en-us/azure/azure-local/manage/guest-attestation-confidential-vm?view=azloc-2609&tabs=attestation-client)  

[confidential-computing-cvm-guest-attestation - GitHub](https://github.com/Azure/confidential-computing-cvm-guest-attestation)

[Attestation Claim sets](https://learn.microsoft.com/en-us/azure/attestation/claim-sets)  

---