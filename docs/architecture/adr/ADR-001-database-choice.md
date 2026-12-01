# ADR-001: Data Platform Strategy - SQL Server 2025

**Status:** Accepted
**Date:** 2026-12-01
**Version:** 2.0
**Owner:** Architecture & Systems Design

---

## 1. Context

The NeuByte platform requires a relational data platform capable of supporting both current application requirements and future enterprise-style analytics workloads.

The platform is being developed within a self-managed virtual machine environment hosted on personal infrastructure. The architecture must support progressive expansion from application development into broader Software Development Life Cycle (SDLC), testing, reporting, and data analytics capabilities.

The selected platform must support:

- Application transactional processing (OLTP)
- Authentication and authorization data
- Audit logging and operational monitoring
- Test Harness execution tracking
- Exception and error analytics
- Reporting and dashboard workloads
- Dimensional modeling and star schema design
- ETL and data movement processes
- Semantic and tabular models
- Power BI reporting and analytics

The solution must also provide a realistic enterprise platform for professional development in:

- Database Administration
- Data Warehousing
- T-SQL Development
- Data Modeling
- ETL Design
- Business Intelligence
- Power BI Development
- Systems Architecture

Multiple database technologies and hosting models were evaluated, including SQL Server, MySQL, PostgreSQL, SQLite, Azure SQL Database, and cloud-managed database services.

---

## 2. Decision

NeuByte will standardize on **Microsoft SQL Server 2025** as the primary data platform.

SQL Server 2025 will be hosted within a virtualized self-managed environment running on local infrastructure.

The platform will serve as the system of record for all application, audit, testing, reporting, and analytical workloads.

The initial database architecture will include the following logical schemas:

| Schema | Purpose |
|----------|----------|
| dbo | Application OLTP data |
| audit | Audit logs and operational history |
| test | Test Harness execution data |
| stage | ETL staging and load processing |
| star | Dimensional models and star schemas |
| admin | Administrative and platform metadata |

This platform establishes a single technology stack capable of supporting both operational and analytical workloads as the NeuByte ecosystem expands.

---

## 3. Rationale

### 3.1 Unified Data Platform Strategy

A primary architectural objective is minimizing unnecessary technology fragmentation.

SQL Server enables support for:

- Application databases
- Test execution tracking
- Audit repositories
- Reporting databases
- Data warehouses
- Power BI semantic models

using a single technology platform.

This reduces operational complexity while providing a consistent development experience.

---

### 3.2 Alignment with Long-Term Analytics Architecture

The planned reporting architecture follows a traditional enterprise analytical model:

```text
Application
      ↓
SQL Server OLTP
      ↓
Audit & Test Data
      ↓
ETL Processing
      ↓
Star Schema
      ↓
Semantic Model
      ↓
Power BI Reporting
```

SQL Server is well suited for every stage of this architecture.

The platform provides mature capabilities for:

- Relational modeling
- Dimensional modeling
- Aggregate processing
- Query optimization
- Reporting workloads
- Data integration

This allows the architecture to evolve without requiring a future database migration.

---

### 3.3 Professional Development Objectives

One of the goals of the NeuByte portfolio is demonstrating practical experience across multiple architectural disciplines.

SQL Server provides opportunities to develop skills in:

- Database Administration
- Query Tuning
- T-SQL Programming
- Backup and Recovery
- Security Design
- Data Warehousing
- Business Intelligence
- Reporting Architecture

These skills align directly with common enterprise environments and strengthen the overall professional portfolio.

---

### 3.4 Native Power BI Integration

Power BI remains the primary reporting and visualization platform for NeuByte.

SQL Server provides:

- Mature connectivity
- Native Microsoft ecosystem integration
- Strong analytical performance
- Familiar tooling
- Simplified report development

This reduces reporting complexity while supporting future dashboard and analytical requirements.

---

### 3.5 Infrastructure Control and Flexibility

Operating in a self-managed VM environment provides:

- Full administrative control
- Local development independence
- VM snapshot capabilities
- Flexible experimentation
- Reduced recurring cloud costs
- Freedom to modify architecture without cloud-provider constraints

This approach is appropriate for an evolving personal platform where experimentation and learning are important objectives.

---

## 4. Alternatives Considered

### 4.1 Azure SQL Database

**Pros**

- Fully managed service
- Automatic backups
- High availability
- Strong Azure integration

**Cons**

- Ongoing subscription costs
- Reduced infrastructure visibility
- Less direct administration experience

**Reason Rejected**

Deferred until there is a business need for cloud-hosted production workloads.

---

### 4.2 Azure Database for MySQL

**Pros**

- Managed service
- Lower administrative overhead

**Cons**

- Separate technology stack
- Reduced alignment with Microsoft analytics tooling
- Additional migration effort if SQL Server is adopted later

**Reason Rejected**

SQL Server provides a more comprehensive long-term platform strategy.

---

### 4.3 PostgreSQL

**Pros**

- Mature open-source platform
- Strong standards compliance
- Rich feature set

**Cons**

- Separate skill ecosystem
- Additional complexity within a Microsoft-centric architecture

**Reason Rejected**

Did not provide sufficient advantages over SQL Server for the intended architecture.

---

### 4.4 MySQL

**Pros**

- Lightweight
- Widely supported
- Large community adoption

**Cons**

- Less alignment with planned Microsoft reporting architecture
- Fewer opportunities for SQL Server-focused skill development

**Reason Rejected**

Does not align as strongly with the broader data platform strategy.

---

### 4.5 SQLite

**Pros**

- Extremely simple deployment
- No server administration

**Cons**

- Limited scalability
- Insufficient enterprise capabilities
- Unsuitable for analytical workloads

**Reason Rejected**

Appropriate for prototypes but not for the intended long-term architecture.

---

### 4.6 SQL Server Express

**Pros**

- No licensing cost
- Familiar tooling

**Cons**

- Resource limitations
- Capacity constraints
- Reduced suitability for analytical growth

**Reason Rejected**

Potential future limitations outweigh short-term benefits.

---

## 5. Consequences

### Positive

- Single enterprise-class data platform
- Strong Power BI integration
- Native support for dimensional modeling
- Excellent T-SQL ecosystem
- Supports SDLC portfolio development
- Simplifies architecture governance
- Enables future semantic models
- Strong backup and recovery capabilities
- Supports application, testing, audit, and reporting workloads
- Reduces future migration risk

### Negative

- Requires database administration knowledge
- Requires patching and maintenance
- Hardware resources remain locally managed
- Greater operational responsibility than managed cloud services
- Future high-availability solutions must be self-designed and implemented

---

## 6. Architecture Principles Supported

This decision supports the following architectural principles:

- Single Source of Truth
- Platform Standardization
- Analytics by Design
- Separation of Operational and Analytical Workloads
- Progressive Enterprise Architecture
- Minimize Technology Proliferation
- Business Intelligence Enablement
- Auditability and Observability

---

## 7. Related Documents

- DataArchitecture.md
- DataWarehouseArchitecture.md
- ReportingArchitecture.md
- SystemArchitecture.md
- InfrastructureArchitecture.md
- TestHarnessArchitecture.md
- ComponentRelationships.md

---

## 8. Version History

| Version | Date | Author | Description |
|---------|---------|---------|---------|
| 1.0 | 2026-05-29 | Gordon | Initial database selection focused on Azure MySQL. |
| 2.0 | 2026-12-01 | Gordon | Replaced Azure MySQL strategy with SQL Server 2025 self-hosted VM architecture. Expanded scope from database selection to enterprise data platform strategy, including OLTP, audit, testing, warehousing, semantic modeling, and Power BI reporting. |

## Final Statement

Microsoft SQL Server 2025 is adopted as the strategic data platform for NeuByte. The platform will support operational processing, testing, auditing, analytical modeling, semantic modeling, and reporting while providing a unified foundation for long-term architectural growth and professional development.
