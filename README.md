# Multi-Region Fleet IoT Database Architecture Using CockroachDB

A distributed database project that demonstrates how to build a geo-partitioned, multi-region IoT fleet management system using CockroachDB, Docker, Python, and SQL.

The project simulates vehicle telemetry, trip tracking, and maintenance records across multiple regions while showcasing CockroachDB’s distributed SQL capabilities such as regional data placement, foreign key enforcement, distributed joins, and replication.

## Tech Stack

<p>
  <img src="https://img.shields.io/badge/Database-CockroachDB-6933FF?logo=cockroachlabs&logoColor=white"/>
  <img src="https://img.shields.io/badge/Containerization-Docker-2496ED?logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/Language-Python-3776AB?logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Query-SQL-336791?logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/Notebook-Jupyter-F37626?logo=jupyter&logoColor=white"/>
  <img src="https://img.shields.io/badge/Deployment-Docker%20Compose-2496ED"/>
  <img src="https://img.shields.io/badge/Architecture-Multi--Region-green"/>
  <img src="https://img.shields.io/badge/Concept-Geo--Partitioning-orange"/>
  <img src="https://img.shields.io/badge/Analysis-DistSQL-yellow"/>
</p>

## Project Overview

This project builds a distributed fleet IoT database system across three regions using CockroachDB. The architecture simulates how an enterprise fleet platform would manage vehicle telemetry, trip records, and maintenance logs across geographically distributed nodes.

The system uses a three-node CockroachDB cluster deployed through Docker Compose, with nodes placed in separate simulated regions:

- `use1` – US East
- `usc1` – US Central
- `usw1` – US West

The database design uses CockroachDB regional tables to keep data close to the originating region while still maintaining global consistency and replication.

## Why This Project Matters

Modern fleet and IoT platforms generate massive amounts of geographically distributed data. Organizations need database systems that can:

- Keep data close to the region where it is generated
- Reduce query latency for regional operations
- Maintain high availability and fault tolerance
- Support globally consistent transactions
- Avoid manual sharding and custom partitioning logic

This project demonstrates how CockroachDB can solve these challenges using geo-partitioned tables, distributed SQL, and built-in replication across multiple regions.

## Project Snapshot

- **Domain:** Fleet Management / IoT
- **Database:** CockroachDB
- **Deployment:** Docker Compose
- **Regions:** US East, US Central, US West
- **Core Tables:** Vehicle, Telemetry, Trip, Maintenance
- **Key Concepts:** Regional by Row, Distributed SQL, Foreign Keys, DistSQL, Replication

## Architecture Preview

![Architecture](images/architecture.jpg)

## Architecture

The Docker setup launches three CockroachDB nodes with region-aware localities:

- `roach1` → `use1`
- `roach2` → `usc1`
- `roach3` → `usw1`

Each node participates in the same CockroachDB cluster and stores replicated data across regions. The Docker Compose configuration includes separate volumes for persistent storage and exposes both SQL and Admin UI ports.

## Database Schema

The project includes four main tables:

### Vehicle
Stores information about vehicles and their assigned operating region.

### Telemetry
Stores IoT metrics such as speed and temperature readings for each vehicle.

### Trip
Stores trip start time, end time, and route details.

### Maintenance
Stores maintenance activity records and inspection notes.

Each table uses:

- UUID primary keys
- Regional locality configuration
- Foreign key relationships
- Distributed row placement based on region

The schema uses CockroachDB’s `REGIONAL BY ROW AS region` feature so records are automatically stored close to their assigned geographic region.

## Business Use Cases

- Fleet monitoring across multiple regions
- Vehicle maintenance planning and service scheduling
- Regional telemetry analysis for performance monitoring
- Trip tracking and route analysis
- Fault-tolerant IoT data storage and reporting
- Distributed analytics for operational decision-making

## Key Features Demonstrated

### 1. Multi-Region Database Deployment
The project deploys a three-node CockroachDB cluster with region-aware localities using Docker Compose.

### 2. Regional Data Placement
Vehicle, telemetry, trip, and maintenance records are stored using region-based locality rules to reduce latency and improve query performance.

### 3. Distributed Telemetry Data
Telemetry records are inserted for multiple vehicles across all regions with sample JSON-based IoT metrics such as speed and temperature.

### 4. Foreign Key Enforcement
The project tests referential integrity by attempting to delete a vehicle that still has dependent telemetry, trip, and maintenance records. CockroachDB correctly blocks the delete operation and preserves consistency through transaction rollback.

### 5. Distributed Joins and Aggregations
The project performs joins between telemetry and vehicle tables and groups results by region to demonstrate CockroachDB’s ability to handle distributed SQL operations transparently.

### 6. Range Distribution Analysis
The project uses `SHOW RANGES` and `EXPLAIN (DISTSQL)` to inspect how CockroachDB distributes ranges and query execution across regions.

## Repository Structure

```text
multi-region-fleet-iot-database-architecture/
│
├── README.md
├── docker-compose.yaml
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   └── distributed_database_analysis.ipynb
│
├── src/
│   └── distributed_database_analysis.py
│
├── reports/
│   ├── distributed_database_report.qmd
│   └── distributed_database_report.pdf
│
├── presentation/
│   └── distributed_database_presentation.pdf
│
└── images/
    ├── architecture.jpg
    ├── table_relationships.jpg
    ├── schema_creation.jpg
    ├── data_distribution.jpg
    ├── distributed_ranges.jpg
    ├── hot_ranges.jpg
    ├── distributed_plan.jpg
    └── ui_nodes.jpg
```

## How to Run

### 1. Start the CockroachDB Cluster

```bash
docker compose up
```

### 2. Verify Containers

```bash
docker ps
```

### 3. Open CockroachDB Admin UI

- Node 1: `http://localhost:8080`
- Node 2: `http://localhost:8081`
- Node 3: `http://localhost:8082`

### 4. Run the Python Analysis Script

```bash
python distributed_database_analysis.py
```

This script:

- Creates the database
- Creates all tables
- Inserts sample data
- Runs distributed queries
- Tests foreign key constraints
- Shows table ranges
- Displays distributed execution plans

## Example Queries

### Show Range Distribution

```sql
SHOW RANGES FROM TABLE vehicle;
SHOW RANGES FROM TABLE telemetry;
SHOW RANGES FROM TABLE trip;
SHOW RANGES FROM TABLE maintenance;
```

### Region-Based Telemetry Aggregation

```sql
SELECT v.region, COUNT(*) AS telemetry_count
FROM telemetry t
JOIN vehicle v USING (vehicle_id)
GROUP BY v.region
ORDER BY v.region;
```

### Distributed Query Plan

```sql
EXPLAIN (DISTSQL)
SELECT v.region, COUNT(*) AS telemetry_count
FROM telemetry t
JOIN vehicle v USING (vehicle_id)
GROUP BY v.region
ORDER BY v.region;
```

## Results and Insights

- Successfully deployed a distributed CockroachDB cluster across three simulated regions
- Implemented region-aware tables using `REGIONAL BY ROW`
- Verified distributed replication and range allocation across nodes
- Demonstrated referential integrity enforcement in a distributed environment
- Validated CockroachDB’s support for distributed joins and aggregations
- Observed distributed query execution plans using `EXPLAIN (DISTSQL)`
- Foreign key constraints prevented invalid deletes and preserved consistency
- Range allocation confirmed that CockroachDB distributed records correctly across regions

## Skills Demonstrated

- Distributed Databases
- CockroachDB
- Geo-Partitioning
- Docker
- SQL
- Python
- IoT Data Modeling
- Distributed Query Optimization
- Database Replication
- Referential Integrity
- DistSQL Query Planning
- Multi-Region System Design

## Future Improvements

- Add real-time telemetry ingestion using Kafka or MQTT
- Integrate Grafana dashboards for monitoring and visualization
- Deploy the cluster to Kubernetes or cloud virtual machines
- Add automated failover testing across regions
- Benchmark query latency and replication overhead
- Simulate larger-scale fleet telemetry workloads
- Add streaming analytics and alerting capabilities

## Conclusion

This project demonstrates how a modern distributed SQL database can support a multi-region IoT workload while preserving transactional consistency, regional locality, and schema integrity. By combining CockroachDB with Docker-based cluster deployment, the implementation shows how geo-partitioned fleet telemetry data can be stored, queried, and analyzed across regions without introducing manual sharding logic at the application layer.

Beyond the implementation itself, the project highlights the practical trade-offs of distributed database systems, including stronger fault tolerance and scalability at the cost of increased operational complexity. Overall, it provides a strong hands-on example of multi-region database architecture, distributed query execution, and region-aware data modeling for real-world fleet management use cases.
