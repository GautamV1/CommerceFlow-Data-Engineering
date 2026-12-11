
# CommerceFlow | End-to-End Data Engineering Pipeline

An end-to-end e-commerce data engineering project implementing incremental data ingestion, Medallion Architecture, Change Data Capture (CDC), automated workflows, cloud database integration, and interactive business intelligence dashboards.

## Project Objective

CommerceFlow transforms raw e-commerce transactional data into reliable, analytics-ready datasets, enabling businesses to monitor revenue, customer behavior, product performance, and seller operations.

## Technology Stack

| Technology | Purpose |
|---|---|
| Databricks | Data engineering platform |
| Apache Spark / PySpark | Distributed data processing |
| Delta Lake | ACID transactions and incremental updates |
| SQL | Data transformation and validation |
| Python | Pipeline development |
| Neon PostgreSQL | Cloud database integration |
| Delta Change Data Feed | Change Data Capture |
| Databricks Workflows | Pipeline orchestration |
| Power BI | Business intelligence |
| GitHub | Version control and documentation |

## System Architecture


```mermaid
flowchart TD
    A[Olist E-commerce Dataset] --> B[Databricks Volumes]
    B --> C[Incremental Ingestion]
    C --> D[Bronze Layer]
    D --> E[Silver Layer]
    E --> F[Gold Layer]
    F --> G[Power BI Dashboards]
    D --> H[Delta Change Data Feed]
    H --> I[Neon PostgreSQL]
    J[Databricks Workflows] -.-> C
    J -.-> E
    J -.-> F
    J -.-> H
```
## Pipeline Automation & Execution

The CommerceFlow pipeline is orchestrated using Databricks Workflows and scheduled to execute automatically every day at 6:00 AM.

The workflow includes:

- Incremental Bronze ingestion
- Neon PostgreSQL synchronization using Delta Change Data Feed
- Silver data cleaning and transformation
- Gold business analytics

Successful scheduled executions demonstrate automated pipeline orchestration, with recent execution times of approximately 3–4 minutes.

![Automated Pipeline Execution](Dashboards/pipeline_execution.png)


## Dataset

Brazilian E-Commerce Public Dataset by Olist.

- 99,441 historical orders
- 112,650 order items
- 93,358 delivered-order customers
- 3,095 sellers
- 74 product categories represented in product analytics

Dataset source:
https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

## Medallion Architecture

### Bronze Layer

- Raw CSV ingestion
- Delta Lake storage
- Ingestion metadata tracking
- Incremental batch processing
- Duplicate prevention
- Delta MERGE operations
- Batch sequence validation

### Silver Layer

- Data cleaning and standardization
- Schema and data type validation
- Null value handling
- Duplicate removal
- Data quality checks
- Invalid record handling
- Analytics-ready datasets

### Gold Layer

Five business-focused analytical tables:

- daily_sales
- category_sales
- product_performance
- customer_analytics
- seller_performance

Gold tables are refreshed from validated Silver datasets.

## Incremental Processing and CDC

The pipeline implements:

- Incremental batch discovery
- Idempotent ingestion
- Delta Lake MERGE operations
- Change Data Feed processing
- Insert, update and delete synchronization
- Transactional PostgreSQL operations
- Version-based checkpoints
- Failure handling and retry support
- Batch execution tracking

## Pipeline Orchestration

Databricks Workflows coordinate ingestion, Silver transformations, Gold aggregations and PostgreSQL synchronization through task dependencies.

## Power BI Dashboards

### 1. Executive Overview

Provides a high-level view of business performance, revenue, order volume and sales trends.

![Executive Overview](Dashboards/01_executive_overview.png)

### 2. Product and Category Analytics

Analyzes product categories, revenue distribution and units sold.

![Product Analytics](Dashboards/02_product_analytics.png)

### 3. Customer Analytics

Analyzes customer spending, geographic distribution and repeat purchase behavior.

![Customer Analytics](Dashboards/03_customer_analytics.png)

### 4. Seller Performance

Evaluates seller revenue, geographic distribution, freight revenue and sales volume.

![Seller Performance](Dashboards/04_Seller_Performance.png)

## Key Business Findings

| Metric | Result |
|---|---:|
| Delivered Order Revenue | R$ 15.42M |
| Delivered Orders | 96,478 |
| Total Customers in Delivered-Order Analytics | 93,358 |
| Average Customer Spending | R$ 165.17 |
| Total Sellers | 3,095 |
| Seller Revenue Across Order Statuses | R$ 15.84M |
| Seller Freight Revenue | R$ 2.25M |

### Business Insights

- Sao Paulo represents the largest customer market by customer volume.
- Health and beauty is a leading product category by revenue.
- Bed, bath and table products lead in units sold.
- Customer segmentation shows that one-time customers significantly outnumber repeat customers.
- Sao Paulo is the leading seller state by revenue.
- Customer retention and geographic diversification represent potential business opportunities.

### Revenue Reconciliation

Delivered-order revenue is R$ 15,419,773.75, while seller revenue across order statuses is R$ 15,843,553.24.

The difference reflects the broader order-status scope of seller analytics. Revenue includes product price and freight charges.

## Data Quality and Reliability

- Primary key validation
- Duplicate detection
- Referential integrity checks
- Schema validation
- Invalid monetary value detection
- Incremental batch tracking
- Transaction rollback testing
- Checkpoint-based recovery

## Repository Structure

    CommerceFlow-Data-Engineering/
    ├── notebooks/
    ├── Dashboards/
    ├── README.md
    ├── .gitignore
    └── LICENSE

## Security

Database credentials are managed using Databricks Secrets rather than hardcoded credentials in the production pipeline.

## Project Limitations

- Historical batch data is used to simulate incremental ingestion.
- Gold analytical tables currently use full-refresh processing.
- Power BI uses imported analytical datasets.
- The project runs within Databricks Free Edition resource limitations.

## Future Enhancements

- Streaming ingestion using Apache Kafka
- Incremental Gold transformations
- CI/CD automation
- Automated pipeline monitoring and alerting
- Infrastructure as Code
- Advanced data quality frameworks

## Author

**Gautam Verma**

MSc Computer Science | Lakehead University

Data Engineering | PySpark | SQL | Databricks | Delta Lake | Power BI

## License

Project code is licensed under the MIT License. The original dataset remains subject to its own licensing terms.
