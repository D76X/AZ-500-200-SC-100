[Exam: Designing Microsoft Azure Infrastructure Solutions (AZ-305)](https://app.pluralsight.com/assessment-pe/designing-microsoft-azure-infrastructure-solutions-az-305/exam)

Each attempt is randomly generated. Retake the exam to gain confidence.
You have 14 days to complete each attempt before it expires.

---

# Q01

You are designing a storage solution for application log files. 
The logs must be durable and available within a single Azure region. 
The solution must protect against a datacenter-level failure within the region. 
You need to provide this protection at the lowest possible cost. 

Which storage redundancy option should you recommend?

Select one answer option below.

### OPTION 01
Read-access geo-redundant storage (RA-GRS)

### OPTION 02
Locally-redundant storage (LRS)

### OPTION 03
Zone-redundant storage (ZRS)

### OPTION 04
Geo-redundant storage (GRS)

---

## Answer

**OPTION 03: Zone-redundant storage (ZRS)**

### Why the selected answer is correct

ZRS synchronously replicates data across three or more Azure availability zones 
in the primary region. Each zone is a separate physical location with independent 
power, cooling, and networking. This means the storage remains durable and available 
if an entire datacenter (zonal or nonzonal) becomes unavailable within the region.

ZRS is the lowest-cost option among the choices that satisfy the requirement:

- LRS is cheaper, but it is not enough because it replicates data within a single physical datacenter 
and does not protect against loss or unrecoverable data if that datacenter has a disaster.

- ZRS satisfies both stated requirements: 
protection from an entire datacenter-level failure and replication only within the selected region.

- GRS and RA-GRS also protect against a datacenter failure, but they add cross-region geo-replication. 
That exceeds the requirement and costs more than ZRS.

Microsoft lists Azure Storage redundancy configurations in least-to-most-expensive order as 
`LRS, ZRS, GRS, and RA-GRS`. Therefore, ZRS is the lowest-cost answer that provides protection 
against a datacenter-level failure within the region.

### Why each unselected answer is incorrect

- **OPTION 01 - Read-access geo-redundant storage (RA-GRS):** RA-GRS replicates data to a geographically distant secondary region and provides read access from the secondary region. It protects against regional disasters, but that is beyond the stated single-region requirement and it is more expensive. Read access to a secondary region is not needed for this scenario.

- **OPTION 02 - Locally-redundant storage (LRS):** LRS keeps replicas in a single physical datacenter in the primary region. It protects against individual drive, server, and rack failures, but Microsoft states that all replicas may be lost or unrecoverable if a disaster such as fire or flooding affects the datacenter. It therefore does not meet the datacenter-level-failure requirement.

- **OPTION 04 - Geo-redundant storage (GRS):** GRS adds asynchronous replication to a secondary region. Because the requirement is to protect against a datacenter-level failure within a region—not a complete regional outage—GRS provides protection beyond the requirement and costs more than ZRS.

### References

- [Azure Storage redundancy - Redundancy in the primary region](https://learn.microsoft.com/azure/storage/common/storage-redundancy#redundancy-in-the-primary-region)
- [Azure Storage redundancy - Locally redundant storage](https://learn.microsoft.com/azure/storage/common/storage-redundancy#locally-redundant-storage)
- [Azure Storage redundancy - Zone-redundant storage](https://learn.microsoft.com/azure/storage/common/storage-redundancy#zone-redundant-storage)
- [Azure Storage redundancy - Redundancy in a secondary region](https://learn.microsoft.com/azure/storage/common/storage-redundancy#redundancy-in-a-secondary-region)
- [Azure Storage redundancy - Durability and availability by outage scenario](https://learn.microsoft.com/azure/storage/common/storage-redundancy#durability-and-availability-by-outage-scenario)
- [Change how a storage account is replicated - Costs associated with changing how data is replicated](https://learn.microsoft.com/azure/storage/common/redundancy-migration#costs-associated-with-changing-how-data-is-replicated)