# Database Backup, Recovery & Replication Assignment

**Student Name:** Hafsa Wadhir Issa  
**Course:** Database Systems

## Introduction

This assignment covers database backup strategies, recovery techniques, PostgreSQL Write-Ahead Logging (WAL), replication, and disaster recovery planning.

## Questions and Answers

### 1. What is the most important practice to make backups trustworthy?

Regularly test restoring them.

**Explanation:** A backup is only trustworthy if it can be successfully restored when needed.

### 2. What is the Write-Ahead Log (WAL) used for?

WAL records database changes before they are written to the main data files. It supports crash recovery, replication, and Point-in-Time Recovery.

### 3. What does Point-in-Time Recovery (PITR) allow you to do?

PITR allows you to restore a database to an exact moment by replaying WAL records after a base backup.

### 4. What is the difference between synchronous and asynchronous streaming replication?

- **Synchronous replication:** The primary server waits for confirmation from a standby server before completing a commit. It provides stronger data protection but may be slower.
- **Asynchronous replication:** The primary server commits without waiting for standby confirmation. It is faster but may lose recent transactions if the primary server fails.

### 5. What do RPO and RTO mean in disaster recovery planning?

- **RPO (Recovery Point Objective):** The maximum amount of data loss an organization can tolerate, measured in time.
- **RTO (Recovery Time Objective):** The maximum amount of time an organization can tolerate before its systems are restored after a failure.

## Conclusion

Backup, recovery, and replication are important for protecting database information. Regular backup restoration tests, WAL, PITR, and proper disaster recovery planning help ensure data availability and business continuity.
