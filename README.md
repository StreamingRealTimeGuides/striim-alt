# Striim Alternatives for Real-Time Data Integration

Technical playbook for evaluating Striim alternatives for change data capture, streaming ETL, and real-time data pipelines.

This repository focuses on architecture patterns, performance tradeoffs, and workload-based selection for event-driven data movement and transformation.

---

## Scope

Covers:

- Change data capture (CDC) pipelines  
- Streaming ETL and ELT architectures  
- Real-time data ingestion  
- Event-driven data integration  
- Database log-based replication  
- Low-latency data movement  

Does not cover batch-only ETL tools.

---

## Core Use Cases

### Change Data Capture  
Log-based replication from OLTP databases into analytical systems.

### Real-Time Data Pipelines  
Continuous ingestion from databases, queues, and SaaS sources.

### Streaming Transformations  
In-flight filtering, enrichment, and routing of events.

### Event-Driven Architectures  
Data propagation between microservices and analytical stores.

---

## Why Consider Alternatives

Teams evaluate alternatives when they need:

- Lower operational complexity  
- Cloud-native deployment models  
- Open streaming ecosystems  
- Better cost scaling  
- SQL-based transformations  
- Managed connectors and pipelines  

---

## System Categories

### Log-Based CDC Engines  
Database replication using transaction logs.

### Streaming Platforms  
Event brokers with connector ecosystems.

### Streaming ETL Tools  
In-flight transformations and routing.

### Managed Data Integration Services  
Fully managed real-time ingestion pipelines.

---

## Evaluation Dimensions

Alternatives are compared across:

- CDC latency  
- Connector coverage  
- Exactly-once vs at-least-once delivery  
- Schema evolution handling  
- Transformation capabilities  
- Operational overhead  
- Scalability and throughput  
- Cost model  

---

## Architecture Patterns

### CDC to Analytical Store  
Database logs → streaming pipeline → OLAP storage

### Event Routing Layer  
Source systems → event broker → multiple sinks

### Streaming ELT  
Raw events → landing storage → incremental transforms

### Real-Time Fan-Out  
Single CDC stream → multiple consumers

---

## Example Playbooks

- Replacing log-based CDC pipelines  
- Designing low-latency database replication  
- Building streaming ingestion for analytics  
- Handling schema evolution in CDC flows  
- Scaling high-throughput event pipelines  

---

## Page Structure

Each wiki page includes:

1. Workload definition  
2. Architecture pattern  
3. Performance model  
4. Implementation steps  
5. Tradeoffs  
6. Related patterns  

---

## Audience

- Data engineers  
- Platform engineers  
- Backend engineers building event-driven systems  
- Teams implementing real-time analytics pipelines  

---

## Principles

- Log-based CDC as source of truth  
- Event-driven data movement  
- Append-only immutable streams  
- Schema evolution support  
- Separation of ingestion and transformation  

---

## License

Documentation for architectural and educational reference.
