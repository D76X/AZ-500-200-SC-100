[Exam: Designing Microsoft Azure Infrastructure Solutions (AZ-305)](https://app.pluralsight.com/assessment-pe/designing-microsoft-azure-infrastructure-solutions-az-305/exam)

Each attempt is randomly generated. Retake the exam to gain confidence.
You have 14 days to complete each attempt before it expires.

---

# Q01

An enterprise needs to create a holistic, up-to-date map of its entire data landscape, 
which spans on-premises file servers, Azure SQL databases, and Azure Data Lake Storage. 
The solution must automatically scan and classify data, track data lineage from source to report, 
and provide a business glossary for data stewards. 

What Azure service should you recommend?

Select one answer option below.

### OPTION 01
Azure Data Factory

### OPTION 02
Azure Synapse Analytics

### OPTION 03
Microsoft Purview

### OPTION 04
Azure Data Catalog (Gen2)

---

## Answer

**Microsoft Purview** (OPTION 03) is the correct answer.

The requirements directly match Microsoft Purview's data-governance capabilities:

- Microsoft Purview provides a unified view of data across an organization's data estate, including hybrid and on-premises, cloud, and multicloud environments.

- `Microsoft Purview Data Map` uses built-in scanning and classification to capture metadata and keep the map of assets up to date.

- `Microsoft Purview can capture lineage` across source, transformation, and reporting systems, showing how data moves and changes.

- Microsoft Purview provides a `Unified Catalog for data discovery and governance`, including business metadata and glossary terms that data stewards can maintain.

---

### Why the other options are incorrect

- **Azure Data Factory (OPTION 01):** Data Factory is a cloud data-integration, orchestration, ETL, and ELT service. It moves and transforms data and can provide pipeline metadata, but it is not the service that creates and governs a holistic enterprise data catalog with data classification and a business glossary.

- **Azure Synapse Analytics (OPTION 02):** Synapse is an enterprise analytics service for data warehousing, Spark, SQL, and data integration. It can analyze data and ingest or transform it through pipelines, but it does not provide the complete enterprise data-map, classification, lineage, and business-glossary capabilities described in the question.

- **Azure Data Catalog (Gen2) (OPTION 04):** This is not an appropriate separate answer for the required solution. Azure Data Catalog was retired on May 15, 2024, and Microsoft directs customers to Microsoft Purview for data-catalog capabilities. "Azure Data Catalog (Gen2)" was used to describe the evolution toward Microsoft Purview/Azure Purview rather than a distinct catalog service for this solution.

## References

1. [Microsoft Purview overview](https://learn.microsoft.com/en-us/purview/purview) - Microsoft Purview provides unified data-governance solutions and visibility across an organization's data estate.
2. [Microsoft Purview data governance overview](https://learn.microsoft.com/en-us/purview/data-governance-overview) - Describes Data Map and Unified Catalog for comprehensive visibility, discovery, governance, lineage, and stewardship.
3. [Microsoft Purview Data Map overview](https://learn.microsoft.com/en-us/purview/data-map) - Describes hybrid, on-premises, and multicloud metadata capture, built-in scanning and classification, and glossary metadata.
4. [Data lineage in Microsoft Purview](https://learn.microsoft.com/en-us/purview/data-gov-classic-lineage) - Explains lineage across sources, transformations, processing systems, and downstream destinations such as reports and dashboards.
5. [Microsoft Purview Unified Catalog](https://learn.microsoft.com/en-us/purview/unified-catalog) - Describes data discovery and data curation for data consumers, owners, and stewards.
6. [Azure Data Factory introduction](https://learn.microsoft.com/en-us/azure/data-factory/introduction) - Azure Data Factory is for cloud data integration and ETL/ELT orchestration and transformation.
7. [What is Azure Synapse Analytics?](https://learn.microsoft.com/en-us/azure/synapse-analytics/overview-what-is) - Synapse brings SQL, Spark, Data Explorer, pipelines, and analytics integration together.
8. [Azure Data Catalog overview](https://learn.microsoft.com/en-us/previous-versions/azure/data-catalog/overview) - States that Azure Data Catalog was retired on May 15, 2024 and directs users to Microsoft Purview.

---

# What is Azure Data Factory?

[Understand Where Azure Data Services Really Fit in Your Data Flow! John Savill's Technical Training](https://www.youtube.com/watch?v=gY_LMZTfsxY)  

`Azure Data Factory (ADF)` is a fully managed, serverless cloud data integration service 
from Microsoft used to move, schedule, and transform data across on-premises, hybrid, and 
multi-cloud environments. 

It does not store data permanently; instead, it orchestrates ETL and ELT pipelines
—pulling data from source systems, optionally shaping it, and loading it into 
warehouses, lakes, or databases. 

[1] (https://azure.microsoft.com/en-gb/products/data-factory?googsrc=ai-uk), 
[2] (https://www.qa.com/resources/guides/what-is-azure-data-factory/?googsrc=ai-uk), 
[3] (https://www.pluralsight.com/resources/blog/cloud/what-is-azure-data-factory-a-beginners-guide-to-adf?googsrc=ai-uk), [4] (https://www.youtube.com/watch?v=GvFI45MDk4I&googsrc=ai-uk)

## Core building blocks

- Pipelines & activities: 
Workflows grouped into logical steps, such as copying files (Copy Activity), 
running mapping data flows, or calling external compute. 

[1] (https://learn.microsoft.com/en-us/azure/data-factory/introduction?googsrc=ai-uk), 
[2] (https://www.geeksforgeeks.org/sql/microsoft-azure-introduction-to-azure-data-factory/?googsrc=ai-uk), 
[3] (https://www.qa.com/resources/guides/what-is-azure-data-factory/?googsrc=ai-uk)

- Linked services & datasets: 
Connection details for data stores and named definitions of the data structures moving through them. 

[1] (https://www.qa.com/resources/guides/what-is-azure-data-factory/?googsrc=ai-uk)

- Triggers: Schedules, tumbling windows, or events that kick off pipeline runs. 

[1] (https://www.pluralsight.com/resources/blog/cloud/what-is-azure-data-factory-a-beginners-guide-to-adf?googsrc=ai-uk), [2] (https://www.geeksforgeeks.org/sql/microsoft-azure-introduction-to-azure-data-factory/?googsrc=ai-uk)

- Integration runtimes: 
Compute infrastructure for cloud execution, private/on-premises connectivity (Self-Hosted), or 
lifting and shifting SSIS packages. 

[1] (https://learn.microsoft.com/en-us/azure/data-factory/?googsrc=ai-uk), 
[2] (https://www.geeksforgeeks.org/sql/microsoft-azure-introduction-to-azure-data-factory/?googsrc=ai-uk), 
[3] (https://azure.microsoft.com/en-gb/products/data-factory?googsrc=ai-uk)

## Key capabilities & limits

- Broad connectivity: 
Over 90 built-in connectors covering databases, object storage, SaaS apps, and other clouds. 

[1] (https://azure.microsoft.com/en-gb/products/data-factory?googsrc=ai-uk), 
[2] (https://www.youtube.com/watch?v=GvFI45MDk4I&googsrc=ai-uk)

- DevOps & monitoring: 
GitHub and Azure DevOps integration for CI/CD, paired with Azure Monitor and portal health panels. 

[1] (https://learn.microsoft.com/en-us/azure/data-factory/introduction?googsrc=ai-uk), [2] (https://www.geeksforgeeks.org/sql/microsoft-azure-introduction-to-azure-data-factory/?googsrc=ai-uk)

- Best fit: 
Batch-oriented ingestion, cloud migrations, and orchestration (including triggering services like Azure Databricks or
Spark). It is not a dedicated real-time stream processor. 

[1] (https://learn.microsoft.com/en-us/azure/data-factory/introduction?googsrc=ai-uk), 
[2] (https://www.geeksforgeeks.org/sql/microsoft-azure-introduction-to-azure-data-factory/?googsrc=ai-uk), [3] (https://www.youtube.com/watch?v=GvFI45MDk4I&googsrc=ai-uk)

- Pricing: 
Consumption-based (pay-as-you-go), billed by orchestration/activity runs, data movement, data flows, 
and any SSIS runtime nodes. 

[1] (https://azure.microsoft.com/en-gb/products/data-factory?googsrc=ai-uk), 
[2] (https://www.qa.com/resources/guides/what-is-azure-data-factory/?googsrc=ai-uk), [3] (https://www.geeksforgeeks.org/sql/microsoft-azure-introduction-to-azure-data-factory/?googsrc=ai-uk)

Microsoft notes that `Data Factory in Microsoft Fabric is the newer generation of ADF`, 
recommending it for net-new data integration projects while supporting upgrades from existing ADF setups. 
You can explore the Azure Data Factory product overview, read the Azure Data Factory introduction docs, 
or open the Azure Data Factory portal. 

[1] (https://adf.azure.com/?googsrc=ai-uk), 
[2] (https://www.youtube.com/watch?v=9FE49BJTbZM&t=31&googsrc=ai-uk), 
[3] (https://learn.microsoft.com/en-us/azure/data-factory/introduction?googsrc=ai-uk), 
[4] (https://azure.microsoft.com/en-gb/products/data-factory?googsrc=ai-uk)  

---
