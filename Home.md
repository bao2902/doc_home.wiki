
# 🏛️ Enterprise Data & Cloud Engineering Portfolio

Welcome to the central documentation hub. This repository organizes end-to-end industry career experience, modern data architectures, AI agent engineering, CI/CD pipelines, best practices, and Infrastructure as Code (IaC) blueprints across the enterprise software and data stack.

<img alt="image" src="https://github.com/user-attachments/assets/a7e3517f-057c-4e10-8efe-f1de21a2b807" />

---

## 💼 Production Projects & Enterprise Experience

Direct link to detailed project breakdowns: **[View All Production Projects](https://github.com/bao2902/doc_project/wiki/Production-Projects)**

### 🏢 KMS Technology
* **Dean Leadership Dashboard Data Solution**
  * *Engineered an end-to-end Snowflake data solution powering executive analytics.*

### 🏢 NashTech
1. **Enterprise Azure SQL Data Warehouse Architectures**
2. **Automated Data Archiving & Lakehouse Integration**
3. **Healthcare Workforce Data Warehouse Modernization**
4. **Environmental Data Platform Engineering**
5. **Media Advertising Database Optimization**

### 🏢 TitanDMS
1. **Enterprise DMS Database Engineering**
2. **Cross-Platform Data Migration**

### 🏢 Cosatech
1. **Cloud Migration Engineering**
2. **Batch Application Development & Support**

### 🏢 CSC (DXC Technology)
1. **Healthcare-Operative Data Framework & Web Applications Maintenance, Support, & Enhancement**

### 🏢 Global Vision
1. **Point Of Sales (POS) Applications Maintenance, Support, & Development**

### 🏢 Viet Knowledge
1. **Accounting & Human Resource Applications Maintenance, Support, & Development**

---

## 🤖 AI Engineering & Development Methodologies

### 🧠 AI Agent Frameworks
* **[1. Define and Use Claude Code Custom Agent Skills](https://github.com/bao2902/doc_claude/wiki/1.-Define-and-Use-Claude-Code-Custom-Agent-Skills)**
  * *Defining, configuring, and invoking custom tools and capabilities within Claude Code workflows.*

### 📋 Spec-Driven Development (SDD)
* **[1. Spec-Driven Development for AWS Glue, Snowflake & Terraform](https://github.com/bao2902/doc_sdd/wiki/1.-Use-Spec%E2%80%90Driven-Development-for-AWS-Glue-PySpark-ETL-Job,-Snowflake-DDL,-and-Terraform-IaC)**
  * *Executable specification workflow generating Glue PySpark ETL scripts, Snowflake DDL schemas, and Terraform IaC.*
* **[2. GitHub Spec-Kit and Claude Code for Spec-Driven Development](https://github.com/bao2902/doc_sdd/wiki/2.-Use-GitHub-Spec-Kit-and-Claude-Code-for-Spec%E2%80%90Driven-Development)**
  * *Combining GitHub Spec-Kit with Claude Code agents for structured, specification-first software engineering.*

---

## 🏗️ Infrastructure as Code (IaC), CI/CD & DevOps

### 🛠️ Terraform & AWS Provisioning
| Step / Component | Architecture Guide | Key Technologies |
| :--- | :--- | :--- |
| **01. Setup** | [Setup Terraform Environment](https://github.com/bao2902/doc_terraform/wiki/1.-Setup-Terraform-environment-to-deploy-AWS-infrastructures) | Terraform CLI, AWS Provider, State Management |
| **02. Pipeline** | [Deploy AWS Glue ETL Job](https://github.com/bao2902/doc_terraform/wiki/2.-Use-Terraform-to-deploy-AWS-Glue-ETL-Job-to-load-data-from-Azure-SQL-Database-to-Snowflake) | Azure SQL $\rightarrow$ AWS Glue $\rightarrow$ Snowflake |
| **03. Monitoring** | [Deploy Job Monitoring Process](https://github.com/bao2902/doc_terraform/wiki/3.-Use-Terraform-to-deploy-Job-Monitoring-Process-with-AWS-EventBridge,-Lambda,-and-SNS) | EventBridge, Lambda, SNS Notifications |

### 🔄 GitHub Actions CI/CD
* **[GitHub Actions & schemachange Deployment for Snowflake](https://github.com/bao2902/doc_github/wiki/Use-GitHub-Actions-workflow-and-schemachange-tool-to-deploy-Snowflake-SQL-scripts)**
  * *Automated DevOps pipeline executing versioned Snowflake SQL scripts using GitHub Actions and schemachange.*

### 🚀 Azure DevOps CI/CD
* **[1. Azure Data Factory CI/CD Pipelines](https://github.com/bao2902/doc_azure_devops/wiki/1.-Use-Azure-DevOps-to-create-Azure-Data-Factory-CI-and-CD-pipelines)**
  * *Automated build and release pipelines deploying ADF ARM templates across environments.*
* **[2. Azure SQL Database CI/CD Pipelines](https://github.com/bao2902/doc_azure_devops/wiki/2.-Use-Azure-DevOps-to-create-Azure-SQL-Database-CI-and-CD-pipelines)**
  * *Database schema build validation and automated DACPAC deployments via Azure DevOps.*

---

## ☁️ AWS Cloud Data Engineering & Automation

### ⚙️ AWS Glue & Serverless ETL
* **[1. Azure SQL to Snowflake via Glue Visual ETL](https://github.com/bao2902/doc_aws_glue/wiki/1.-Use-Glue-Visual-ETL-to-load-data-from-Azure-SQL-Database-to-Snowflake)**
  * *GUI-driven ETL pipeline loading data into Snowflake staging.*
* **[2. Glue Crawler & Workflow Setup](https://github.com/bao2902/doc_aws_glue/wiki/2.-Use-Glue-crawler-and-workflow)**
  * *Automated Data Catalog schema discovery and job orchestration.*
* **[3. DynamoDB to Amazon S3 (Zero-ETL)](https://github.com/bao2902/doc_aws_glue/wiki/3.-Use-Glue-Zero-ETL-to-load-data-from-DynamoDB-to-S3)**
  * *Continuous, low-latency replication of NoSQL data into S3.*
* **[9. AWS Glue Best Practices](https://github.com/bao2902/doc_aws_glue/wiki/9.-AWS-Glue-Best-Practices)**
  * *Optimization guidelines for partitioning, DPU sizing, bookmarking, and Spark tuning.*

### ⚡ AWS Lambda Automation & Security
* **[1. Serverless Glue Job Monitoring](https://github.com/bao2902/doc_aws_lambda/wiki/1.-Monitor-AWS-Glue-ETL-Job-with-CloudWatch,-EventBridge,-Lambda,-and-SNS)**
  * *Real-time alert system using CloudWatch, EventBridge, Lambda, and SNS.*
* **[2. Automated Key-Pair & PAT Rotation](https://github.com/bao2902/doc_aws_lambda/wiki/2.-Use-AWS-Lambda-to-rotate-RSA-key-pairs-and-Programmatic-Access-Tokens-in-AWS-Secrets-Manager-and-Snowflake)**
  * *Serverless credential lifecycle management rotating RSA key pairs and Programmatic Access Tokens across AWS Secrets Manager and Snowflake.*

---

## 🗄️ Data Warehousing & Cloud Databases

### ❄️ Snowflake Data Cloud & Security
Security governance, multi-cloud storage integrations, applications, and architectural standards in Snowflake.

| Category | Deep-Dive Implementation | Focus Area |
| :--- | :--- | :--- |
| **Security & Auth** | [1. Security & Access Control](https://github.com/bao2902/doc_snowflake/wiki/1.-Use-Snowflake-RSA-Key%E2%80%90Pair-Authentication,-Dynamic-Data-Masking,-Column%E2%80%90Level-Encryption-&-Decryption) | RSA Key-Pair, Dynamic Data Masking, Column Encryption |
| **External Integrations**| [2. External Cloud Storage Access](https://github.com/bao2902/doc_snowflake/wiki/2.-Use-Snowflake-to-query-AWS-S3-and-Azure-Storage) | Querying AWS S3 & Azure Storage |
| **Code Execution** | [3. Python Execution & Notebooks](https://github.com/bao2902/doc_snowflake/wiki/3.-Use-Snowflake-Python-File-and-Notebook) | Snowpark Python scripts & Snowflake Notebooks |
| **Analytics & Apps** | [4. Streamlit Apps & Semantic Layer](https://github.com/bao2902/doc_snowflake/wiki/4.-Use-Snowflake-Streamlit-App-and-Semantic-View) | Native Streamlit Applications & Semantic Views |
| **Governance & Standards**| [9. Snowflake Best Practices](https://github.com/bao2902/doc_snowflake/wiki/9.-Snowflake-Best-Practices) | Virtual warehouse sizing, clustering, RBAC, and cost governance |

### 🔷 Azure SQL Database & Relational Data Warehousing
* **[1. Kimball Star Schema Design in Azure SQL Database](https://github.com/bao2902/doc_azure_sql_database/wiki/1.-Design-and-Implement-Kimball-Star-Schema-Data-Warehouse-in-Azure-SQL-Database)**
  * *Dimensional modeling, Fact and Dimension table design, and relational DW implementation.*
* **[9. Azure SQL Database Best Practices](https://github.com/bao2902/doc_azure_sql_database/wiki/9.-Azure-SQL-Database-Best-Practices)**
  * *Indexing strategies, query performance tuning, partitioning, and security hardening.*

---

## 🧱 Azure Data Platform & Lakehouse Governance

### 🏭 Azure Data Factory (ADF)
* **[1. ETL/ELT Orchestration & `adf_publish` Deployment](https://github.com/bao2902/doc_azure_data_factory/wiki/1.-Use-Azure-Data-Factory-for-ETL-ELT-and-publish-artifacts-to-adf_publish-branch)**
  * *Building data integration pipelines and publishing ARM template artifacts to the `adf_publish` branch.*
* **[9. Azure Data Factory Best Practices](https://github.com/bao2902/doc_azure_data_factory/wiki/9.-Azure-Data-Factory-Best-Practices)**
  * *Pipeline parameterization, integration runtime sizing, error handling, and metadata-driven orchestration.*

### 🧱 Azure Databricks Lakehouse & Governance
Unified Lakehouse architecture, Delta Lake ingestion, real-time streaming, and enterprise IAM security.

* **[1. Azure Databricks Infrastructure Setup](https://github.com/bao2902/doc_azure_databricks/wiki/1.-Create-Azure-Databricks-infrastructures)**
  * *Cloud workspace provisioning, storage access, and resource configuration.*
* **[1.2 Enterprise IAM & Service Principal Integration](https://github.com/bao2902/doc_azure_databricks/wiki/1.2.-Integrate-Databricks-workspace-access-with-Microsoft-Entra-ID-and-Service-Principals-using-Azure-Managed-Identities)**
  * *Workspace access control with Microsoft Entra ID and Azure Managed Identities.*
* **[2.1 Azure SQL to Databricks Catalog](https://github.com/bao2902/doc_azure_databricks/wiki/2.1.-Use-Databricks-Ingestion-Pipeline-to-load-data-from-Azure-SQL-Database-to-Databricks-Catalog)**
  * *Managed ingestion pipelines loading relational data into Catalog tables.*
* **[2.2 Azure Storage to Unity Catalog](https://github.com/bao2902/doc_azure_databricks/wiki/2.2.-Use-Databricks-Notebook-to-load-data-from-Azure-Storage-to-Databricks-Unity-Catalog)**
  * *Notebook-driven data loading with Unity Catalog governance.*
* **[2.3 Auto Loader & Lakeflow Job Execution](https://github.com/bao2902/doc_azure_databricks/wiki/2.3.-Use-Databricks-Auto-Loader-and-Lakeflow-Job-to-load-data-from-Catalog-Volume-to-Delta-Table)**
  * *Incremental file ingestion using Auto Loader and Lakeflow Job workflows.*
* **[2.4 PySpark Structured Streaming Transformation](https://github.com/bao2902/doc_azure_databricks/wiki/2.4.-Use-Databricks-PySpark-Structured-Streaming-to-transform-data-from-Catalog-Volume-to-Delta-Table)**
  * *Real-time continuous stream processing and transformations into Delta tables.*
* **[2.5 Databricks Lakeflow Spark Declarative Pipeline](https://github.com/bao2902/doc_azure_databricks/wiki/2.5.-Use-Databricks-Lakeflow-Spark-Declarative-Pipeline-to-load-data-from-Unity-Catalog-Volume-to-Delta-Table)**
  * *Declarative data pipeline management from Unity Catalog Volume to Delta tables.*
* **[2.6 Advanced Workflows & Delta CDF Processing](https://github.com/bao2902/doc_azure_databricks/wiki/2.6.-Combine-Notebook-Widgets,-Auto-Loader,-Job-API,-Stream%E2%80%90Static-Join,-and-Delta-Change-Data-Feed)**
  * *Parametrized ingestion utilizing Notebook Widgets, Job API automation, Stream-Static Joins, and Delta Change Data Feed (CDF).*

---

## 🔄 Ingestion, Streaming & Transformation (ELT / Reverse ETL)

### ⚡ Streaming & Log-Based CDC
* **[1. PostgreSQL to Snowflake via Kafka CDC](https://github.com/bao2902/doc_logbasedcdc/wiki/1.-Use-Kafka-to-stream-data-from-PostgreSQL-to-Snowflake)**
  * *Log-based Change Data Capture with Debezium, Apache Kafka, and Snowflake Sink.*

### 🚚 Fivetran Ingestion & Activations
* **[1. On-Premises SQL Server to Snowflake Ingestion](https://github.com/bao2902/doc_fivetran/wiki/1.-Use-Fivetran-to-load-data-from-On-Premise-SQL-Server-to-Snowflake)**
  * *Automated raw database ingestion to Snowflake staging.*
* **[2. Fivetran & dbt Core Data Transformation](https://github.com/bao2902/doc_fivetran/wiki/2.-Use-Fivetran-and-dbt-Core-to-transform-data-in-Snowflake)**
  * *In-warehouse modeling integrated with Fivetran connectors.*
* **[3. Snowflake to AWS S3 Reverse ETL](https://github.com/bao2902/doc_fivetran/wiki/3.-Use-Fivetran-Activations-Reverse-ETL-to-move-data-from-Snowflake-to-AWS-S3)**
  * *Data activation moving refined Snowflake tables back to cloud storage.*

### 🛠️ dbt Transformation Architecture
* **[1. dbt Cloud & Fivetran Transformations](https://github.com/bao2902/doc_dbt/wiki/1.-Use-dbt-Cloud-and-Fivetran-to-transform-data-in-Snowflake)**
  * *Managed dbt Cloud CI/CD orchestration, scheduled runs, and documentation.*

---

## 📜 API Design & Data Documentation

* **[1. OpenAPI Specification Management with Redocly](https://github.com/bao2902/doc_openapi/wiki/1.-Use-Redocly-to-lint,-preview,-and-build-OpenAPI-Specification)**
  * *API schema linting, interactive previewing, and automated HTML documentation builds.*