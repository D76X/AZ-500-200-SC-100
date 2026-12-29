[Exam: Designing Microsoft Azure Infrastructure Solutions (AZ-305)](https://app.pluralsight.com/assessment-pe/designing-microsoft-azure-infrastructure-solutions-az-305/exam)

Each attempt is randomly generated. Retake the exam to gain confidence.
You have 14 days to complete each attempt before it expires.

---

# Q05

A team of data scientists needs to perform complex, iterative data preparation and machine learning model training on a petabyte-scale dataset. The team is highly proficient in Python and Apache Spark and requires a collaborative, notebook-based environment. The solution must be highly optimized for Spark workloads. Which service should you recommend?

Select one answer option below.

### OPTION 01
Azure Synapse Analytics with Spark pools

### OPTION 02
Azure Databricks

### OPTION 03
Azure Data Factory with Mapping Data Flows

### OPTION 04
Azure Machine Learning

---

## Answer

**OPTION 02: Azure Databricks**

### Why the selected answer is correct

Azure Databricks is the strongest match for the requirements:

- It is a unified analytics and data-science platform that combines Apache Spark, collaborative notebooks, data engineering, and machine-learning tools.
- Databricks notebooks support Python, SQL, Scala, and R, and provide real-time coauthoring, versioning, comments, and built-in collaboration features.
- The platform provides Spark-native data preparation, ETL, distributed processing, MLflow, and Databricks Runtime for Machine Learning.
- It is designed for large-scale analytics and can scale storage and compute for petabyte-scale data workloads.

The team is already proficient in Python and Apache Spark, so a Spark-optimized Databricks environment lets it use familiar code and tools directly in collaborative notebooks. Iterative exploration, feature preparation, distributed model training, experiment tracking, and production orchestration can all be handled in the same data-and-AI platform.

### Why each unselected answer is incorrect

- **OPTION 01 - Azure Synapse Analytics with Spark pools:** Azure Synapse Spark pools are a valid managed Apache Spark platform and support Python, PySpark, notebooks, data preparation, MLlib, and autoscaling. However, Synapse is a broader analytics, SQL warehouse, and data-integration workspace. Azure Databricks is the more direct fit when the central requirement is a collaborative, Python-and-Spark-focused environment optimized for data science and iterative machine-learning development on very large datasets.

- **OPTION 03 - Azure Data Factory with Mapping Data Flows:** Mapping Data Flows provide visual, code-free data transformations running on scaled-out Apache Spark clusters. They are primarily an ETL and orchestration solution for Azure Data Factory pipelines, not an interactive notebook environment for iterative data science and model experimentation. They do not best match the team's need to write Python and Spark code collaboratively.

- **OPTION 04 - Azure Machine Learning:** Azure Machine Learning is purpose-built to manage the machine-learning lifecycle, including collaborative notebooks, experimentation, distributed training, hyperparameter tuning, MLOps, and model deployment. It is a strong choice for ML operations, but it is less directly optimized as the team's primary interactive Apache Spark data-preparation environment. Azure Machine Learning can integrate with Spark through Azure Synapse or serverless Spark compute, whereas Azure Databricks is the Spark-native collaborative platform described by this scenario.

### References

1. [What is Azure Databricks?](https://learn.microsoft.com/azure/databricks/introduction) - Describes Azure Databricks as a unified analytics platform for enterprise data, analytics, and AI at scale, including Apache Spark, Python, and machine-learning use cases.

2. [Databricks notebooks](https://learn.microsoft.com/azure/databricks/notebooks/) - Describes notebooks as the primary tool for data science and machine-learning workflows, with support for Python and real-time collaboration.

3. [Collaborate using Azure Databricks notebooks](https://learn.microsoft.com/azure/databricks/notebooks/notebooks-collaborate) - Provides notebook sharing, comments, and real-time coauthoring capabilities.

4. [Machine learning on Azure Databricks](https://learn.microsoft.com/azure/databricks/machine-learning/) - Covers Databricks machine-learning tools, MLflow, and Databricks Runtime for Machine Learning.

5. [What is Apache Spark in Azure Synapse Analytics?](https://learn.microsoft.com/azure/synapse-analytics/spark/apache-spark-overview) - Confirms that Synapse Spark pools support data preparation, machine learning, notebooks, PySpark, autoscaling, and large-scale processing, but this question is more specifically asking for the Spark-optimized collaborative data-science platform.

6. [What is Azure Machine Learning?](https://learn.microsoft.com/azure/machine-learning/overview-what-is-azure-machine-learning) - Describes Azure Machine Learning's MLOps, notebook, experimentation, and model lifecycle capabilities.

7. [Mapping data flows in Azure Data Factory](https://learn.microsoft.com/azure/data-factory/concepts-data-flow-overview) - Describes mapping data flows as visual, code-free transformations executed on Spark clusters within data pipelines.