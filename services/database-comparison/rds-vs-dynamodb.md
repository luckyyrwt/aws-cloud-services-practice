# Amazon RDS vs Amazon DynamoDB

## 1. Introduction

Amazon RDS and Amazon DynamoDB are two database services provided by AWS.

Both services are used to store, manage, and retrieve application data, but they work differently and are designed for different requirements.

- **Amazon RDS:** A managed relational database service that supports SQL-based database engines.
- **Amazon DynamoDB:** A fully managed NoSQL database service that supports key-value and document data models.

## 2. What is Amazon RDS?

Amazon RDS (Relational Database Service) is a managed relational database service provided by AWS.

It allows users to create and manage relational databases without handling the underlying database infrastructure.

### Supported Database Engines

- MySQL
- PostgreSQL
- MariaDB
- Oracle
- Microsoft SQL Server
- IBM Db2
- Amazon Aurora

### Important Features

- Relational database management.
- SQL-based queries.
- Tables, rows, and columns.
- Relationships between tables.
- Automated backups.
- Database snapshots.
- Read replicas.
- Multi-AZ deployment options.
- VPC and security group integration.

### Example

An employee management application can use RDS MySQL to store employee information.

```sql
CREATE TABLE employees (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100),
    salary DECIMAL(10,2)
);
```

## 3. What is Amazon DynamoDB?

Amazon DynamoDB is a fully managed NoSQL database service provided by AWS.

It supports key-value and document data models and is designed for applications requiring fast and predictable data access at scale.

### Important Features

- NoSQL database.
- Key-value and document data models.
- Flexible item structure.
- Automatic scaling options.
- On-demand and provisioned capacity modes.
- High availability across multiple Availability Zones.
- Global Tables for multi-region replication.
- Backup and recovery features.
- Integration with AWS services.

### Example

An application can store user information in a DynamoDB table.

Example item:

```json
{
  "UserID": "101",
  "Name": "Lucky",
  "Email": "lucky@example.com",
  "City": "Noida"
}
```

In DynamoDB, data is stored as items containing attributes.

## 4. RDS vs DynamoDB – Key Differences

| Feature | Amazon RDS | Amazon DynamoDB |
|---|---|---|
| Database Type | Relational | NoSQL |
| Data Model | Tables, rows, columns | Tables, items, attributes |
| Query Language | SQL | DynamoDB API and PartiQL |
| Schema | Defined table structure | Flexible item attributes |
| Relationships | Supports relationships and joins | No traditional SQL joins |
| Scaling | Depends on engine and instance configuration | Managed scaling options |
| Infrastructure | DB instance or cluster, depending on engine | Serverless managed service |
| Data Access | SQL queries | Key-based access, Query and Scan |
| High Availability | Multi-AZ options | Managed multi-AZ architecture |
| Best For | Relational and transactional applications | High-scale key-value and document workloads |

## 5. Data Structure Difference

### Amazon RDS

RDS uses a relational data structure.

Example: Employees table

| ID | Name | Department |
|---|---|---|
| 101 | Lucky | IT |
| 102 | Rahul | HR |
| 103 | Aman | Finance |

Data is organized into rows and columns.

### Amazon DynamoDB

DynamoDB stores data as items with attributes.

Example:

```json
{
  "UserID": "101",
  "Name": "Lucky",
  "Department": "IT"
}
```

Different items in the same table can have different non-key attributes.

## 6. Scaling Difference

### Amazon RDS

- Vertical scaling can be performed by changing the DB instance class.
- Read replicas can help distribute read traffic for supported engines.
- Multi-AZ deployments improve availability.
- Scaling options depend on the selected database engine.

### Amazon DynamoDB

- Supports On-Demand and Provisioned capacity modes.
- Can automatically adjust capacity when configured with Auto Scaling.
- Designed to handle large-scale workloads.
- Does not require users to manage database servers.

## 7. Availability and Reliability

### Amazon RDS

- Automated backups.
- Manual DB snapshots.
- Multi-AZ deployment options.
- Failover support for supported configurations.
- Read replicas for supported engines.

### Amazon DynamoDB

- Data is managed across multiple Availability Zones.
- Supports backups and point-in-time recovery.
- Supports Global Tables for multi-region replication.

## 8. Use Cases

### When to Use Amazon RDS

RDS is suitable for applications requiring relational database functionality.

Examples:

- Employee Management Systems.
- Banking applications.
- E-commerce order management.
- Inventory management.
- Applications requiring SQL queries and table relationships.

### When to Use Amazon DynamoDB

DynamoDB is suitable for applications requiring key-value or document data access at scale.

Examples:

- Gaming applications.
- Shopping carts.
- User session management.
- IoT applications.
- Real-time applications.
- Applications requiring high-scale key-based access.

## 9. Advantages

### Amazon RDS

- Supports multiple relational database engines.
- Provides SQL-based operations.
- Supports relationships and joins.
- Provides automated backups.
- Reduces database administration work.

### Amazon DynamoDB

- Fully managed NoSQL database.
- Flexible data model.
- Managed scaling options.
- High availability.
- Suitable for large-scale key-value and document workloads.
- Integrates with other AWS services.

## 10. Limitations and Considerations

### Amazon RDS

- Requires database engine and instance configuration.
- Scaling and performance depend on the selected engine and instance.
- Database connections and network access must be configured.
- Costs depend on instance, storage, backups, and other features.

### Amazon DynamoDB

- Does not provide traditional relational joins.
- Data modelling requires careful partition-key selection.
- Query operations depend on table keys and indexes.
- Scan operations can consume significant read capacity.
- Costs depend on capacity mode, storage, requests, and additional features.

## 11. Important Interview Questions

**Q1. What is Amazon RDS?**

Amazon RDS is a managed relational database service provided by AWS that supports multiple database engines such as MySQL, PostgreSQL, and MariaDB.

**Q2. What is Amazon DynamoDB?**

Amazon DynamoDB is a fully managed NoSQL database service that supports key-value and document data models.

**Q3. What is the main difference between RDS and DynamoDB?**

RDS is a relational database service that uses SQL, whereas DynamoDB is a NoSQL database service that uses key-value and document data models.

**Q4. Does DynamoDB use SQL?**

DynamoDB primarily uses its API operations. It also supports PartiQL, which provides SQL-compatible query syntax for supported operations.

**Q5. Which database is suitable for an employee management application?**

RDS can be suitable when the application requires relational tables, SQL queries, and relationships between data.

**Q6. Which database is suitable for gaming applications?**

DynamoDB can be suitable for gaming workloads requiring high-scale, low-latency key-value access.

**Q7. Does DynamoDB require server management?**

No. DynamoDB is a fully managed service, so users do not manage database servers.

**Q8. Does RDS support automated backups?**

Yes. Amazon RDS supports automated backups and manual DB snapshots.

## 12. Quick Revision

- RDS = Relational Database Service.
- DynamoDB = NoSQL Database Service.
- RDS uses SQL-based relational database engines.
- DynamoDB supports key-value and document data models.
- RDS organizes data into tables, rows, and columns.
- DynamoDB organizes data into tables, items, and attributes.
- RDS supports relationships and joins.
- DynamoDB uses partition keys and optional sort keys.
- RDS supports instance-based scaling and read replicas.
- DynamoDB supports managed capacity and scaling options.

---

**Conclusion**

Amazon RDS and DynamoDB serve different database requirements.

RDS is suitable for relational applications that require structured data, SQL queries, and relationships.

DynamoDB is suitable for applications that require scalable key-value or document data access with a flexible data model.

The choice depends on application architecture, data structure, access patterns, performance requirements, and cost.
