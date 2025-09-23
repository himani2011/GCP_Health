🚀 RCM Data Lake Project (Healthcare Domain | Google Cloud Platform)

I designed and developed an end-to-end data lake solution for Revenue Cycle Management (RCM) in the healthcare sector, enabling providers and insurers to streamline billing, claims, and revenue operations.


Built a data lake on GCP integrating data from EMR (Cloud SQL), insurance claims (flat files), and healthcare APIs (CPT, NPI, ICD).

Designed metadata-driven ETL pipelines with PySpark, Dataproc, and Cloud Composer (Airflow), reducing manual intervention and ensuring scalability.

Implemented Medallion Architecture (Bronze–Silver–Gold layers) for raw, cleansed, and business-ready datasets.

Applied Slowly Changing Dimensions (SCD Type 2) for historical patient and transaction tracking.

Standardized multi-hospital data into a Common Data Model (CDM) for cross-hospital analytics.

Automated deployment using GitHub + Cloud Build (CI/CD) for data pipelines and workflows.

Integrated logging, error handling, monitoring, and IAM-based access controls for reliability, compliance (HIPAA), and security.

Delivered KPI dashboards and reporting on BigQuery, providing actionable insights into claims approval rates, payment delays, and revenue optimization.

🔹 Business Impact:

Streamlined claims processing and payment tracking.

Reduced data integration complexity across multiple hospitals.

Improved visibility into financial performance through automated reporting.
