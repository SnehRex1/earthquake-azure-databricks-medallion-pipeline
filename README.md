# 🌍 Earthquake Data Engineering Pipeline using Azure Databricks

![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-EF3E42?style=for-the-badge&logo=databricks&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![ADLS Gen2](https://img.shields.io/badge/ADLS%20Gen2-0089D6?style=for-the-badge)
![Unity Catalog](https://img.shields.io/badge/Unity%20Catalog-FF3621?style=for-the-badge)

---

## 📌 Project Overview

This project demonstrates an **end-to-end Data Engineering Pipeline** built using **Azure Databricks**, **Azure Data Lake Storage Gen2 (ADLS Gen2)**, **Unity Catalog**, and **PySpark** following the **Medallion Architecture (Bronze → Silver → Gold)**.

The pipeline ingests earthquake data, processes and transforms it across multiple layers, and stores the curated results in ADLS Gen2.

The project also includes:

- Automated Job Orchestration
- Unity Catalog External Locations
- Bronze → Silver → Gold data flow
- Scheduled pipeline execution
- End-to-End monitoring using Databricks Jobs

---

# 🏗️ Architecture

> Add your architecture image here.
<img width="1801" height="897" alt="image" src="https://github.com/user-attachments/assets/1ae5ad2f-5aa2-462c-98f5-853b5a3f15b6" />

<img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/41356a62-185e-44b5-8106-d2d81181fea4" />

```markdown
![Architecture](architecture/architecture.png)
```

---

# ⚙️ Tech Stack

| Technology                   | Purpose                |
| ---------------------------- | ---------------------- |
| Azure Databricks             | Data Processing        |
| PySpark                      | Data Transformation    |
| Azure Data Lake Storage Gen2 | Data Storage           |
| Unity Catalog                | Data Governance        |
| Databricks Jobs              | Workflow Orchestration |
| Python                       | Data Processing        |
| REST API                     | Data Source            |

---

# 📂 Project Structure

```text
earthquake-azure-databricks-pipeline

│
├── README.md
│
├── architecture
│   └── architecture.png
│
├── notebooks
│   ├── Bronze Notebook.ipynb
│   ├── Silver Notebook.ipynb
│   └── Gold Notebook.ipynb
│
├── screenshots
│   ├── 01-resource-group.png
│   ├── 02-storage-account-containers.png
│   ├── 03-unity-catalog-external-locations.png
│   ├── 04-bronze-container.png
│   ├── 05-silver-container.png
│   ├── 06-gold-container.png
│   ├── 07-job-pipeline.png
│   ├── 08-job-success-graph.png
│   ├── 09-job-timeline.png
│   └── 10-job-list-view.png
│
└── requirements.txt
```

---

# 🔄 Medallion Architecture

This project follows the **Bronze → Silver → Gold** architecture.

---

## 🥉 Bronze Layer

### Objective

Ingest raw earthquake data from the source API and store it without major transformations.

### Operations

- Extract data from Earthquake API
- Minimal transformations
- Store raw records in ADLS Bronze container
- Maintain ingestion date partitions

### Storage

```text
abfss://bronze@saearthquakepipeline.dfs.core.windows.net/
```

### Screenshot

```markdown
![Bronze Container](screenshots/04-bronze-container.png)
```

---

## 🥈 Silver Layer

### Objective

Clean and transform raw data.

### Operations

- Remove duplicates
- Handle null values
- Standardize schema
- Add derived columns
- Write transformed data to Silver container

### Storage

```text
abfss://silver@saearthquakepipeline.dfs.core.windows.net/
```

### Screenshot

```markdown
![Silver Container](screenshots/05-silver-container.png)
```

---

## 🥇 Gold Layer

### Objective

Create curated datasets ready for analytics and reporting.

### Operations

- Aggregate earthquake information
- Generate business-ready datasets
- Store final output in Gold container

### Storage

```text
abfss://gold@saearthquakepipeline.dfs.core.windows.net/
```

### Screenshot

```markdown
![Gold Container](screenshots/06-gold-container.png)
```

---

# ☁️ Azure Resources

### Resource Group

```markdown
![Resource Group](screenshots/01-resource-group.png)
```

Resources used:

- Azure Databricks Workspace
- Azure Storage Account
- Azure Resource Group

---

# 📦 Storage Account Containers

The project uses separate containers for each Medallion layer.

```markdown
![Containers](screenshots/02-storage-account-containers.png)
```

Containers:

- bronze
- silver
- gold

---

# 🔐 Unity Catalog External Locations

Unity Catalog External Locations are configured for all three layers.

```markdown
![Unity Catalog](screenshots/03-unity-catalog-external-locations.png)
```

Configured External Locations:

| Name   | URL                                                      |
| ------ | -------------------------------------------------------- |
| bronze | abfss://bronze@saearthquakepipeline.dfs.core.windows.net |
| silver | abfss://silver@saearthquakepipeline.dfs.core.windows.net |
| gold   | abfss://gold@saearthquakepipeline.dfs.core.windows.net   |

---

# 🚀 Job Orchestration

Databricks Jobs orchestrate the complete pipeline.

Workflow:

```text
Bronze
   ↓

Silver
   ↓

Gold
```

---

## Pipeline Graph

```markdown
![Pipeline Graph](screenshots/07-job-pipeline.png)
```

---

## Timeline View

```markdown
![Timeline](screenshots/09-job-timeline.png)
```

---

## List View

```markdown
![List View](screenshots/10-job-list-view.png)
```

---

# 📈 Pipeline Execution

The pipeline executes sequentially:

1. Bronze Notebook executes.
2. Raw earthquake data is stored in ADLS Bronze.
3. Silver Notebook cleans and transforms data.
4. Cleaned data is stored in ADLS Silver.
5. Gold Notebook creates curated datasets.
6. Final results are stored in ADLS Gold.

---

# 📝 Setup Instructions

1. Create Azure Resource Group

2. Create Azure Storage Account

3. Create Containers:

```text
bronze
silver
gold
```

4. Create Azure Databricks Workspace

5. Configure Unity Catalog

6. Create External Locations

7. Import notebooks into Databricks

8. Create Databricks Job:

```text
Bronze
   ↓

Silver
   ↓

Gold
```

9. Schedule and Run the pipeline.

---

# 🔮 Future Improvements

- Add Delta Lake tables
- Add Delta Live Tables (DLT)
- Add CI/CD using GitHub Actions
- Integrate Azure Data Factory
- Add Data Quality checks
- Add Power BI dashboard

---

# 👨‍💻 Author

**Sneh Gupta**

- B.Tech CSE, SRM Institute of Science and Technology
- Azure & Data Engineering Enthusiast

LinkedIn:

```text
https://linkedin.com/in/sneh-gupta-755175167
```

---

⭐ If you found this project useful, consider giving it a star.
