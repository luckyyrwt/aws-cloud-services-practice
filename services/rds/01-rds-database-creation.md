
# Amazon RDS – Full Configuration and Practical Guide

## 1. Introduction to Amazon RDS

Amazon RDS (Relational Database Service) is a managed database service provided by AWS.

It allows users to create, operate, and manage relational databases in the cloud.

AWS handles various database administration tasks such as infrastructure management, backups, software patching, and maintenance.

## 2. RDS Database Creation – AWS Management Console

### Step 1: Open Amazon RDS
- Sign in to the AWS Management Console.
- Search for Amazon RDS.
- Open the RDS dashboard.
- Click on Create database.

### Step 2: Database Creation Method
- Standard create
- Easy create

### Step 3: Select Database Engine

Available database engines:
- MySQL
- PostgreSQL
- MariaDB
- Oracle
- Microsoft SQL Server
- Amazon Db2

### Step 4: Select Engine Version
- Choose the required database engine version.
- Check the supported versions before creating the database.

### Step 5: Select Template

Available templates may include:
- Free tier
- Dev/Test
- Production

### Step 6: Database Settings
- DB instance identifier
- Master username
- Master password
- Confirm password

### Step 7: Instance Configuration
- DB instance class
- Instance family
- Instance size
- Compute resources

### Step 8: Storage Configuration
- Storage type
- Allocated storage
- Storage autoscaling
- Provisioned IOPS (if supported)

### Step 9: Availability and Durability
- Single-AZ deployment
- Multi-AZ deployment

### Step 10: Connectivity Configuration
- Virtual Private Cloud (VPC)
- DB subnet group
- Public access
- Availability Zone
- VPC security group
- Database port (MySQL default: 3306)

### Step 11: Additional Configuration
- Initial database name
- Backup retention period
- Backup window
- Encryption
- Monitoring
- Maintenance window
- Deletion protection

### Step 12: Create Database
- Review all configurations.
- Click Create database.
- Wait until the database status becomes Available.

## 3. RDS Database Connectivity

After creating the RDS instance, there are different ways to connect to it.

### Method 1: Connect RDS to an EC2 Instance

- Open the RDS database details.
- Configure connectivity with the EC2 instance, if using the RDS console Connect to EC2 option.
- Configure the required security groups.
- Allow MySQL traffic on port 3306 from the EC2 security group.
- Install the MySQL client on EC2.
- Connect using the RDS endpoint.

### Method 2: Connect Using RDS Endpoint

- Open the RDS database details.
- Copy the database endpoint.
- Note the database port.
- Open MySQL Workbench or another MySQL client.
- Enter the endpoint, port, username, and password.
- Establish the database connection.

## 4. Connecting EC2 to RDS – Practical

### Step 1: Connect to EC2

Connect to the EC2 instance using SSH.

### Step 2: Install MySQL Client

```bash
sudo apt update
sudo apt install mysql-client -y
```

### Step 3: Configure RDS Security Group

- Open the RDS security group.
- Go to Inbound rules.
- Add a rule:
  - Type: MySQL/Aurora
  - Port: 3306
  - Source: EC2 instance security group

This allows the EC2 instance to connect to RDS.

### Step 4: Connect to RDS Using Endpoint

**Command Syntax:**

```bash
mysql -h <RDS-ENDPOINT> -P 3306 -u <USERNAME> -p
```

Command breakdown:

- `mysql`: MySQL client command.
- `-h`: Specifies the RDS endpoint.
- `-P`: Specifies the database port.
- `-u`: Specifies the database username.
- `-p`: Prompts for the database password.

Enter the database password when prompted.

### Step 5: Verify Connection

After successful connection, the MySQL prompt will appear.

Run:

```sql
SHOW DATABASES;
```

To exit MySQL:

```sql
EXIT;
```

## 5. Working with MySQL Database

After connecting to RDS, perform basic SQL operations.

### Create a Database

```sql
CREATE DATABASE database_name;
```

### Select a Database

```sql
USE database_name;
```

### Create a Table

```sql
CREATE TABLE table_name (
    id INT PRIMARY KEY,
    name VARCHAR(50)
);
```

### Insert Records

```sql
INSERT INTO table_name (id, name)
VALUES (1, 'Lucky');
```

### Retrieve Records

```sql
SELECT * FROM table_name;
```

### Update Records

```sql
UPDATE table_name
SET name = 'New Name'
WHERE id = 1;
```

### Delete Records

```sql
DELETE FROM table_name
WHERE id = 1;
```

## 6. Amazon RDS Using AWS CLI

Learn to manage RDS instances using AWS CLI.

### Configure AWS CLI

```bash
aws configure
```

### List DB Instances

```bash
aws rds describe-db-instances
```

### Create a DB Instance

```bash
aws rds create-db-instance \
  --db-instance-identifier <DB-INSTANCE-ID> \
  --db-instance-class <INSTANCE-CLASS> \
  --engine mysql \
  --master-username <USERNAME> \
  --master-user-password <PASSWORD> \
  --allocated-storage <STORAGE-IN-GB>
```

### Describe a DB Instance

```bash
aws rds describe-db-instances \
  --db-instance-identifier <DB-INSTANCE-ID>
```

### Delete a DB Instance

```bash
aws rds delete-db-instance \
  --db-instance-identifier <DB-INSTANCE-ID> \
  --skip-final-snapshot
```

**Note:** These are general command syntaxes. Additional options such as VPC security groups, subnet groups, backups, and public accessibility may be required when creating an actual instance. Do not use real passwords in shared command history or GitHub documentation.

## 7. RDS Backup and Recovery

- Automated backups
- Manual DB snapshots
- Restore database from snapshot
- Backup retention period

## 8. Important RDS Concepts

- DB Instance
- Database Engine
- DB Instance Identifier
- DB Instance Class
- Storage
- DB Subnet Group
- VPC
- Security Group
- Endpoint
- Availability Zone
- Multi-AZ Deployment
- Automated Backups
- DB Snapshots

## 9. Important Notes

- Amazon RDS is a managed relational database service.
- MySQL uses port 3306 by default.
- The RDS endpoint is used to connect applications and clients to the database.
- Security groups control network access to RDS.
- EC2 and RDS must have suitable network connectivity.
- Public access should only be enabled when required.
- Never upload database passwords or access credentials to GitHub.
- Always delete unused practice resources to avoid unnecessary AWS charges.

---

**Documentation Status:** In Progress

More configurations, practical steps, screenshots, and AWS CLI commands will be added while learning and practising Amazon RDS.
