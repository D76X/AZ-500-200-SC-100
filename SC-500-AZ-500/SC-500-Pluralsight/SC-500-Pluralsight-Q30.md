# Answer to Q30

The three best-fitting options are **OPTION 03**, **OPTION 06**, and **OPTION 05**.

### Explanation of the Correct Choices

The solution requires a multi-stage process using Azure Data Collection Rules (DCR) data flows to achieve granular cost control and real-time analytics needs:

1.  **OPTION 03: Configure a custom log table using the Logs Ingestion API and a data collection rule, defining a custom schema for ClaimsPortal.**
    *   **Why it's correct:** Since ClaimsPortal uses a custom, on-premises log format that does not match any built-in Sentinel table, the Logs Ingestion API is the mandatory starting point. It allows the team to define a precise, custom schema for the raw, verbose data structure, fulfilling requirement 1.
    *   **References:** [https://learn.microsoft.com/en-us/azure/azure-monitor/logs/logs-ingestion-api-overview?googsrc=ai-uk]

2.  **OPTION 06: Route only the audit-relevant records through an ingestion-time transformation into an Analytics-plan custom table.**
    *   **Why it's correct:** This step directly addresses requirement 2. By using an ingestion-time transformation within the DCR, only the security-relevant audit events are parsed and sent to the high-cost, high-query tier (`Analytics-plan`). This ensures these critical events are available for near-real-time KQL querying, while the noise is filtered out immediately upon ingestion, saving query costs.
    *   **References:** [https://techcommunity.microsoft.com/blog/coreinfrastructureandsecurityblog/optimize-azure-log-costs-split-tables-and-use-the-auxiliary-tier-with-dcr/4439560?googsrc=ai-uk]

3.  **OPTION 05: Route the remaining diagnostic records through a separate data flow into an Auxiliary-plan custom table.**
    *   **Why it's correct:** This is the cost optimization step, addressing requirement 3. The high-volume, low-value diagnostic noise is filtered out by the DCR and streamed into a separate table provisioned in the cheaper `Auxiliary-plan` tier. This meets the requirement of retaining the data cheaply while limiting its analytical query capability to minimize billing.
    *   **References:** [https://www.linkedin.com/posts/cnemnom_microsoftsentinel-azuremonitor-auxiliarylogs-activity-7341452105049673729-ezT5?googsrc=ai-uk]

### Why the Unselected Options are Incorrect

*   **OPTION 01 (OfficeActivity connector):** This connector is specifically designed for Microsoft 365/Office 365 audit data and cannot ingest or structure an arbitrary, custom-formatted, on-premises log file from ClaimsPortal.
*   **OPTION 02 & OPTION 04 (Full Analytics-plan + Time-based transition):** Relying on the interactive-to-archive transition after 90 days (Options 02 and 04) only manages *storage aging* cost, not the immediate *ingestion* cost. Ingesting 800 GB/day of pure diagnostic noise at the full Analytics-tier rate is prohibitively expensive, regardless of subsequent storage tiering. The solution must reduce the ingress volume at the source.  

Each attempt is randomly generated. Retake the exam to gain confidence.
You have 14 days to complete each attempt before it expires.

---

# Q30

Woodgrove Bank operates a custom line-of-business application named ClaimsPortal that writes roughly 800 GB per day of verbose, diagnostic-level application logs to a set of on-premises text files. A much smaller stream of security-relevant audit events, such as login attempts and permission changes, is embedded within the same log files. The security team's existing Microsoft Sentinel workspace, SentinelWS-Prod, already ingests SigninLogs and OfficeActivity through standard analytics-tier tables.

The team needs to bring ClaimsPortal's logs into SentinelWS-Prod so the audit-relevant events are available for near-real-time analytics rules and full-price interactive queries, while the high-volume diagnostic noise is retained at the lowest possible ingestion and retention cost and is never evaluated by an analytics rule. The solution must:

1. Ingest the raw log files using a mechanism that supports a fully custom schema, since ClaimsPortal's log format doesn't match any built-in Sentinel table.

2. Route only the audit-relevant subset of each log entry into a table billed and queried at full Analytics-tier cost.

3. Store the remaining diagnostic-level content in a separate table billed at a substantially lower per-GB ingestion cost, accepting a more limited query experience for that table.

Which three actions should the team take?

---

### OPTION 01
Configure the OfficeActivity data connector to ingest ClaimsPortal's raw on-premises log files alongside existing Office 365 audit data

### OPTION 02
Ingest all of Claims Portal's logs into an Analytics-plan table and move older data into long-term retention after 90 days

### OPTION 03
Configure a custom log table using the Logs Ingestion API and a data collection rule, defining a custom schema for Claims Portal

### OPTION 04
Ingest all of ClaimsPortal's logs at full Analytics-tier cost, then rely on the interactive-to-archive transition after 90 days to cut cost

### OPTION 05
Route the remaining diagnostic records through a separate data flow into an Auxiliary-plan custom table

### OPTION 06
Route only the audit-relevant records through an ingestion-time transformation into an Analytics-plan custom table

---

The three best-fitting options in the image are the custom Logs Ingestion API setup and the two DCR data-flow routing choices that split audit and diagnostic records by tier: [1] (https://learn.microsoft.com/en-us/azure/sentinel/data-transformation?googsrc=ai-uk), [2] (https://techcommunity.microsoft.com/blog/coreinfrastructureandsecurityblog/optimize-azure-log-costs-split-tables-and-use-the-auxiliary-tier-with-dcr/4439560?googsrc=ai-uk), [3] (https://www.linkedin.com/posts/cnemnom_microsoftsentinel-azuremonitor-auxiliarylogs-activity-7341452105049673729-ezT5?googsrc=ai-uk)
1. Configure a custom log table using the Logs Ingestion API and a data collection rule, defining a custom schema for ClaimsPortal — Custom application logs from on-premises systems don't fit built-in connectors; using a Data Collection Rule (DCR) with the Logs Ingestion API overview on Microsoft Learn lets you define the schema and apply ingestion-time transformations. [1] (https://learn.microsoft.com/en-us/azure/azure-monitor/logs/logs-ingestion-api-overview?googsrc=ai-uk), [2] (https://learn.microsoft.com/en-us/azure/sentinel/data-transformation?googsrc=ai-uk), [3] (https://learn.microsoft.com/en-us/azure/sentinel/configure-data-transformation?googsrc=ai-uk)
2. Route only the audit-relevant records through an ingestion-time transformation into an Analytics-plan custom table — Keeps security/audit events hot for hunting, detections, and alerts while dropping or diverting noise before Analytics billing. [1] (https://techcommunity.microsoft.com/blog/coreinfrastructureandsecurityblog/optimize-azure-log-costs-split-tables-and-use-the-auxiliary-tier-with-dcr/4439560?googsrc=ai-uk), [2] (https://techcommunity.microsoft.com/blog/coreinfrastructureandsecurityblog/save-ingestion-costs-by-splitting-logs-into-multiple-tables-and-opting-for-the-b/4230861?googsrc=ai-uk), [3] (https://www.linkedin.com/posts/cnemnom_microsoftsentinel-azuremonitor-auxiliarylogs-activity-7341452105049673729-ezT5?googsrc=ai-uk)
3. Route the remaining diagnostic records through a separate data flow into an Auxiliary-plan custom table — DCR dataFlows can split streams so lower-value, high-volume diagnostic data lands in a cheaper tier instead of paying full Analytics rates. [1] (https://learn.microsoft.com/en-us/azure/azure-monitor/data-collection/data-collection-transformations?googsrc=ai-uk), [2] (https://techcommunity.microsoft.com/blog/coreinfrastructureandsecurityblog/optimize-azure-log-costs-split-tables-and-use-the-auxiliary-tier-with-dcr/4439560?googsrc=ai-uk), [3] (https://www.linkedin.com/posts/cnemnom_microsoftsentinel-azuremonitor-auxiliarylogs-activity-7341452105049673729-ezT5?googsrc=ai-uk)

Why the other three are weaker

• OfficeActivity data connector: Built for Microsoft 365/Office 365 audit activity, not arbitrary on-premises custom log files.
• All logs into Analytics + long-term retention at 90 days / interactive-to-archive transition: Retention/archive tiers help with storage aging, not reducing the upfront ingestion cost of noisy diagnostic records. [1] (https://learn.microsoft.com/en-us/azure/azure-monitor/logs/data-platform-logs?googsrc=ai-uk), [2] (https://www.linkedin.com/posts/cnemnom_microsoftsentinel-azuremonitor-auxiliarylogs-activity-7341452105049673729-ezT5?googsrc=ai-uk)

---