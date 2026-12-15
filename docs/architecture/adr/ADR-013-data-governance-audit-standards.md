# ADR-013: Database Governance Standards

**Status:** Accepted
**Date:** 2026-11-08
**Owner:** Architecture & Systems Design

---

# 1. Context

The Fitness platform utilizes a single SQL Server database containing multiple schemas with distinct architectural responsibilities.

These schemas support:

- Operational transaction processing
- Diagnostics and observability
- Data warehousing
- Reporting and analytics
- Governance and engineering metrics

A single governance model applied uniformly across all schemas introduces unnecessary constraints and does not reflect the differing responsibilities of operational, audit, warehouse, and reporting structures.

The platform therefore requires a unified governance strategy that establishes common governance principles while allowing schema-specific implementations.

---

# 2. Decision

The Fitness platform shall implement governance standards based upon schema responsibility.

The governance strategy shall support:

- Data traceability
- Auditability
- Operational monitoring
- Historical analysis
- Data lineage
- Reporting consistency
- Data warehouse integration

Governance requirements shall vary by schema purpose rather than enforcing identical governance columns across all database objects.

---

# 3. Governance Principles

## 3.1 Data Traceability

Significant business data shall be traceable throughout its lifecycle.

Traceability may include:

- Record creation
- Record modification
- Record deletion
- Record ownership
- Historical versioning
- ETL lineage
- Warehouse lineage

The implementation mechanism may vary by schema.

---

## 3.2 Database as Source of Truth

SQL Server remains the authoritative source of truth.

Governance controls may be implemented through:

- Constraints
- Views
- Stored Procedures
- Triggers
- ETL Processes
- Validation Tests

Application logic shall not circumvent governance controls.

---

## 3.3 Explicit Governance

Governance requirements shall be documented and validated through automated testing whenever practical.

Database governance standards should be enforced through:

- Build validation
- Deployment validation
- Continuous integration pipelines

---

## 3.4 Reporting Consistency

Reporting consumers should not require awareness of:

- Soft delete implementation
- Data warehouse structure
- Lifecycle management implementation details

Reporting structures shall expose consistent business semantics.

---

# 4. Schema Governance Standards

## 4.1 dbo (Operational OLTP) Schema Governance

### Purpose

The dbo schema contains operational OLTP entities representing current application state.

Examples:

- User
- Workout
- Exercise
- Program
- Notification

### Required Governance Columns

Mutable business entities shall normally contain:

```sql
created_date         DATETIME2
created_user_id      INT NULL
last_update_date     DATETIME2
last_update_user_id  INT NULL
deleted_flag         BIT
```

### Optional Governance Columns

The following columns may be implemented when additional auditability is required:

```sql
deleted_date         DATETIME2 NULL
deleted_user_id      INT NULL
```

### Governance Objectives

The dbo schema supports:

- Record lifecycle tracking
- User accountability
- Operational auditing
- Soft deletion
- Data quality management

---

## 4.2 audit (Diagnostics & Observability) Schema Governance

### Purpose

The audit schema contains diagnostics, telemetry, auditing, and observability structures.

Examples:

- ErrorLog
- ErrorCatalog
- Severity
- Verbosity
- EtlRunLog

### Governance Model

Audit structures are generally append-only.

Historical visibility is preferred over lifecycle management.

### Typical Governance Attributes

Depending upon table purpose:

```sql
created_date
correlation_id
reference_code
severity_id
source_system
```

### Soft Delete Guidance

Append-only logging structures should not implement soft deletion unless explicitly justified.

### Governance Objectives

The audit schema supports:

- Diagnostics
- Root cause analysis
- Operational monitoring
- System observability
- Capacity planning
- Reliability analysis

---

## 4.3 star (Data Warehouse) Schema Governance

### Purpose

The star schema supports analytical workloads and data warehousing.

Examples:

- FactWorkoutLog
- FactUserWeight
- FactUserExerciseLog
- FactUserExerciseSetLog
- DimUser
- DimDate
- DimExercise
- DimErrorCode

### Governance Model

Governance focuses on lineage, historical accuracy, and ETL traceability rather than operational auditing.

### Fact Table Standards

Fact tables should support lineage and ETL traceability.

Typical governance attributes:

```sql
load_date
etl_batch_id
source_system
```

Additional lineage columns may be added as warehouse requirements evolve.

### Dimension Table Standards

Dimensions supporting historical analysis should implement Slowly Changing Dimension (SCD) patterns when required.

Typical governance attributes:

```sql
effective_start_date
effective_end_date
is_current_record
etl_batch_id
```

### Unknown Member Standards

Dimensions should contain an Unknown member record where practical.

Typical implementation:

```text
Surrogate Key = 0
Business Key = Unknown
```

The unknown member supports:

- Referential integrity
- ETL reliability
- Fact loading continuity
- Data quality analysis

### Governance Objectives

The star schema supports:

- Historical reporting
- Trend analysis
- Slowly changing dimensions
- Data lineage
- Analytical consistency
- Power BI analytics

---

## 4.4 datamart (Reporting & Analytics) Schema Governance

### Purpose

The datamart schema exposes reporting-friendly structures for downstream consumers.

Examples:

- vwWorkoutSummary
- vwUserProgress
- vwApplicationHealth
- vwErrorAnalysis

### Governance Model

Datamart objects typically consist of views and reporting projections.

Governance focuses on reporting correctness rather than ownership of audit columns.

### Reporting Standards

Views should:

- Present current-state business information
- Exclude soft-deleted records when appropriate
- Simplify reporting consumption
- Hide implementation details
- Support stable reporting semantics

### Example

```sql
CREATE VIEW datamart.vwExercise
AS
SELECT
    exercise_id,
    exercise_name,
    exercise_type_id
FROM dbo.exercise
WHERE deleted_flag = 0;
```

### Governance Objectives

The datamart schema supports:

- Reporting consistency
- Reduced dashboard complexity
- Simplified Power BI models
- Stable reporting semantics

---

## 4.5 github (Governance & Engineering Analytics) Schema Governance

### Purpose

The github schema supports repository governance, SDLC reporting, engineering analytics, and portfolio management.

Examples:

- Repository metadata
- Labels
- Milestones
- Issues
- Pull requests
- Workflow execution history

### Governance Model

The github schema represents imported operational metadata.

Governance focuses on:

- Data lineage
- Source traceability
- Historical analysis
- Reporting accuracy

### Governance Objectives

The github schema supports:

- SDLC reporting
- Repository governance
- Engineering analytics
- Portfolio management
- Historical trend reporting

---

# 5. Reference Data Governance

Reference data is governed data.

Examples:

- ErrorCode
- Severity
- WorkoutType
- NotificationType
- EventType

Reference tables support:

- Application behavior
- Reporting dimensions
- Diagnostics
- ETL processing
- Warehouse structures

Reference data should follow the same governance standards as operational data when mutable.

---

## 5.1 Application Alignment

Where application enumerations exist, the database remains authoritative.

Examples:

- ErrorCode
- Severity

Automated tests shall validate alignment between:

```text
Application Definitions
          ↔
Database Reference Data
```

The purpose of these tests is to prevent drift between application code and governed database values.

---

## 6. Governance Validation

Governance standards shall be treated as executable architectural rules rather than passive documentation.

Where practical, compliance with governance requirements shall be validated through automated testing, metadata analysis, schema inspection, configuration review, deployment verification, and application-level governance checks.

Validation activities may include, but are not limited to:

- Database schema validation
- Reference data validation
- Entity Framework model validation
- Security and RBAC validation
- Configuration compliance validation
- Deployment artifact validation
- Architectural standards enforcement
- Naming convention enforcement
- Documentation completeness verification

### 6.1 Governance Rule Framework

Governance validation shall be implemented through a metadata-driven rule framework.

Governance rules shall be maintained within the audit schema and may be organized by rule category, object type, severity, and execution scope.

Example governance categories include:

- Schema Validation
- Table Validation
- Constraint Validation
- Column Validation
- Security Validation
- Deployment Validation
- Configuration Validation
- Reference Data Validation
- Application Validation

Rules shall be executable individually or as part of a governance suite execution.

### 6.2 Governance Execution Model

Governance validation may be performed by multiple execution engines.

Examples include:

- SQL Server Metadata Rules
- Entity Framework Validation Rules
- Application Configuration Rules
- TestHarness Governance Rules
- Deployment Validation Rules

Each execution engine shall produce findings using a common governance reporting model.

Governance execution engines shall remain independent of business application logic.

### 6.3 Governance Severity Classification

Governance findings shall be classified according to severity.

Supported severity levels include:

| Severity | Description |
|-----------|-------------|
| Info | Informational finding with no immediate action required |
| Low | Governance recommendation or minor standards violation |
| Medium | Governance issue requiring planned remediation |
| High | Significant governance issue that may impact reliability, quality, or maintainability |
| Critical | Governance issue requiring immediate attention due to operational, security, deployment, or architectural risk |

Severity classification shall support reporting, dashboarding, prioritization, and remediation planning.

### 6.4 Governance Result Storage

Governance results shall be persisted as structured records rather than transient pass/fail messages.

Validation findings shall be stored in a governance execution result repository to support:

- Historical analysis
- Trend reporting
- Dashboard reporting
- Recommendation generation
- Audit readiness
- Root-cause analysis
- Release readiness reviews

A governance result may identify:

- Schema
- Object
- Column
- Constraint
- Related Object
- Rule Executed
- Severity
- Finding Message

The objective of governance validation is to identify actionable findings rather than merely report pass/fail status.

Rules that produce no findings shall be considered compliant for the evaluated scope.

### 6.5 Governance Delta Detection

Governance validation shall compare expected architectural state against actual deployed state and identify deviations, inconsistencies, and configuration drift.

Detected deviations may include:

- Schema Drift
- Security Drift
- Environment Drift
- Reference Data Drift
- Configuration Drift
- Deployment Drift
- Application Drift

Validation results should support both current-state analysis and historical trend tracking.

### 6.6 Governance Reporting

Governance findings shall be reportable through dashboards, reports, scheduled summaries, and management scorecards.

Reporting consumers may include:

- Development
- Quality Assurance
- Business Analysis
- Project Management
- Operations
- Security
- Architecture

Governance reports should emphasize:

- Findings
- Severity
- Trends
- Recommendations
- Remediation Progress

The primary objective of governance validation is not solely to determine pass or fail status.

The primary objective is to detect, classify, prioritize, track, and communicate governance deltas that may impact system quality, security, compliance, deployment readiness, or operational stability.
---

# 7. Data Warehouse and ETL Considerations

The governance model shall support future ETL operations.

Governed structures should provide sufficient metadata to support:

- Fact creation
- Dimension creation
- Historical tracking
- Data lineage
- Reporting validation

The platform architecture shall favor:

```text
OLTP (dbo)
      ↓
Audit & Diagnostics (audit)
      ↓
ETL
      ↓
Data Warehouse (star)
      ↓
Datamart
      ↓
Power BI
```

---

# 8. Consequences

## Positive

- Consistent governance strategy
- Clear schema responsibilities
- Improved diagnostics
- Better historical reporting
- Stronger data lineage
- Easier CI/CD validation
- Better Power BI integration
- Reduced reporting ambiguity
- Improved warehouse quality
- Stronger metadata governance

## Negative

- Additional governance documentation
- Additional validation requirements
- Increased testing effort
- Increased schema discipline requirements

---

# 9. Related Documents

- ADR-001 Database Choice (Superseded)
- ADR-010 Logging Severity and Verbosity Strategy
- ADR-011 Entity Framework Core Data Access Strategy
- ADR-012 Migration from Azure MySQL to SQL Server 2025
- ADR-014 Security Architecture (Planned)
- ADR-015 Entity Framework Core Context Strategy (Planned)
- DataArchitecture.md
- ReportingArchitecture.md
- SystemArchitecture.md

---

# 10. Version History

| Version | Date | Author | Description |
|----------|----------|----------|----------|
| 2.0 | 2026-10-31 | Gordon | Revised governance strategy from universal governance columns to schema-specific governance standards supporting operational, audit, warehouse, and reporting responsibilities. |
| 2.1 | 2026-11-08 | Gordon | Added warehouse governance standards, unknown-member governance, github schema governance, and expanded automated governance validation requirements. |
