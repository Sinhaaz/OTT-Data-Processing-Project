# OTT-Data-Processing-Project
In this project we will be using On-premise device to get the data, will be using ADF and Azure Synapse Analytics as the ETL tool for orchestration and transformation and getting final insights through Medallion Architecture.

**Complete Flow:**

```mermaid
flowchart TD
    A[💻 On-Premise] --> B[📄 CSV files]
    B --> C[🥉 BRONZE<br/>Raw / Unprocessed Data]
    C --> D[🥈 SILVER<br/>Cleaned / Structured Data]
    D --> E[🥇 GOLD<br/>Business-Ready Analytics]
    E --> F[📊 Power BI / SQL / Reports]
    F --> G[👥 Business Users]
```

📜 [Certificate](https://github.com/Sinhaaz/OTT-Data-Processing-Project/blob/main/ADF%2BSynapse%20Analytics%20End%20to%20End%20ETL%20Project%20Certificate.pdf)

📜 [Project PDF](certificates/certificate.pdf)