# Setup Guide

This document explains how to recreate the Earthquake Data Engineering Pipeline using Azure Databricks.

---

# Prerequisites

You need:

- Azure Subscription
- Azure Databricks Workspace
- Azure Storage Account (ADLS Gen2 enabled)
- Unity Catalog enabled
- Python 3.x
- Basic knowledge of PySpark

---

# Step 1: Create Resource Group

Create a Resource Group.

Example:

Name:

```text
rg-databricks-earthquake-pipeline
```

Location:

```text
East US
```

---

# Step 2: Create Azure Storage Account

Create an Azure Storage Account with:

- Hierarchical Namespace Enabled
- Standard Performance
- LRS Redundancy

Example:

```text
saearthquakepipeline
```

---

# Step 3: Create Containers

Create the following containers:

```text
bronze

silver

gold
```

These represent the Medallion Architecture layers.

---

# Step 4: Create Azure Databricks Workspace

Create:

```text
db-earthquake-dev
```

Open the workspace after deployment.

---

# Step 5: Configure Unity Catalog

Enable Unity Catalog.

Create:

- Storage Credential
- External Locations

Example:

```text
bronze

abfss://bronze@saearthquakepipeline.dfs.core.windows.net/


silver

abfss://silver@saearthquakepipeline.dfs.core.windows.net/


gold

abfss://gold@saearthquakepipeline.dfs.core.windows.net/
```

---

# Step 6: Import Notebooks

Import the following notebooks:

```text
Bronze Notebook.ipynb

Silver Notebook.ipynb

Gold Notebook.ipynb
```

---

# Step 7: Bronze Layer

Purpose:

- Extract earthquake data
- Store raw data in Bronze

Output:

```text
abfss://bronze@saearthquakepipeline.dfs.core.windows.net/
```

---

# Step 8: Silver Layer

Purpose:

- Clean data
- Remove duplicates
- Handle null values
- Apply transformations

Output:

```text
abfss://silver@saearthquakepipeline.dfs.core.windows.net/earthquake_events_silver
```

---

# Step 9: Gold Layer

Purpose:

- Generate curated datasets
- Prepare data for analytics

Output:

```text
abfss://gold@saearthquakepipeline.dfs.core.windows.net/earthquake_events_gold
```

---

# Step 10: Create Databricks Job

Create a Job with the following flow:

```text
Bronze

↓

Silver

↓

Gold
```

Configure dependencies:

- Silver depends on Bronze
- Gold depends on Silver

---

# Step 11: Schedule Pipeline

Create a trigger.

Example:

```text
Daily

06:30 AM

Asia/Kolkata
```

---

# Step 12: Monitor Execution

Use:

- Graph View
- Timeline View
- List View

to monitor pipeline execution and troubleshoot failures.

---

# Expected Output

After successful execution:

✔ Raw earthquake data stored in Bronze

✔ Cleaned data stored in Silver

✔ Curated data stored in Gold

✔ Databricks Job executes successfully

✔ Pipeline runs automatically on schedule

---

# Repository Structure

```text
earthquake-azure-databricks-medallion-pipeline

├── architecture
│   └── architecture.png

├── docs
│   ├── project-overview.md
│   └── setup-guide.md

├── notebooks
│   ├── Bronze Notebook.ipynb
│   ├── Silver Notebook.ipynb
│   └── Gold Notebook.ipynb

├── screenshots

└── README.md
```
