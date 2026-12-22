# big data management systems project

Project Overview
This repository contains a distributed big data processing project developed using **Apache Spark** and **Hadoop HDFS**, designed to run on a **Kubernetes** cluster (as well as locally for testing and validation). The project focuses on large-scale analysis of **New York City Yellow Taxi** trip records, covering infrastructure configuration, ETL preprocessing, and multi-API analytical workloads.

Architecture & Infrastructure
* Environment & Connectivity: Configured on Windows via WSL (Ubuntu) with OpenVPN access to the lab cluster, managed through `kubectl` and `k9s` within a dedicated namespace.
* **Storage Layer (HDFS):** Input datasets, processed outputs, and Spark event logs are stored on HDFS (`hdfs://hdfs-namenode:9000`, with NameNode Web UI on port `9870`), configured via standard Hadoop and Spark environment variables.
* Technology Stack: Java 8, Hadoop Client 3.4.1, and Apache Spark (3.5.x, Hadoop 3 build).
* Execution Modes: Supports both `local[*]` deployment for rapid development/testing and Spark on Kubernete in cluster mode via `spark-submit`, allowing configurable executor counts, CPU cores, and memory allocation for scaling experiments.

Data Pipeline (ETL)
The project uses historical and recent NYC Yellow Taxi datasets alongside a geographic taxi zone lookup table (`yellow_tripdata_2015.csv`, `yellow_tripdata_2024.csv`, and `taxi_zone_lookup.csv`).
To optimize I/O performance and query execution times, both Java and PySpark ingestion scripts were implemented to convert the raw CSV files into columnar Apache Parquet format stored directly in HDFS.

Analytical Scope & Spark APIs

The workloads demonstrate and compare multiple Apache Spark programming abstractions across the same underlying datasets:
* RDD API:Low-level distributed transformations, key-value aggregations, and outer joins across multi-year records.
* DataFrame API:Structured aggregations, time-based feature extraction, dataset joins, and resource-scaled execution pipelines.
* Spark SQL: Declarative analytical processing using temporary views, conditional filtering, and relational joins.

Key Technical Notes
* Parquet-to-RDD Handling:Because Parquet is a binary columnar format rather than plain text, RDD-based pipelines leverage Spark's Parquet reader prior to converting records into `JavaRDD` structures.
* Security Best Practice: Lab credentials, VPN profiles (`.ovpn`), and Kubernetes configuration files (`~/.kube/config`) are strictly excluded from version control.
* Future Enhancements: Standardizing HDFS path parameters via command-line arguments, benchmarking execution plans with `.explain()`, and expanding automated performance comparisons across varying cluster resource configurations.
