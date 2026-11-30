# ADR-016: Configuration Governance and Delta Detection Framework

- Status: Accepted
- Date: 2026-11-29
- Deciders: Solution Architecture Team
- Technical Story: Establish a framework for detecting, classifying, tracking, and reporting configuration drift across application, database, security, and deployment environments.

---

# Context

The platform contains multiple architectural sources of truth that evolve independently throughout the Software Development Lifecycle (SDLC).

These sources include:

- Entity Framework Core models
- Database schemas
- Database security models
- Reference data
- Application configuration
- Environment deployments
- Governance standards
- Architectural specifications

As the platform grows, differences may emerge between expected and actual states.

Examples include:

- Database tables existing without corresponding Entity Framework mappings
- Entity Framework entities existing without deployed database objects
- Security permissions differing from approved RBAC specifications
- Development, QA, and Production environments diverging from one another
- Reference data becoming inconsistent across environments
- Governance standards becoming unenforced or outdated

Traditional testing approaches focus primarily on pass/fail outcomes. While valuable, pass/fail testing does not provide sufficient visibility into architectural drift, deployment readiness, governance compliance, or configuration management concerns.

The organization requires a systematic approach to:

- Detect change
- Classify differences
- Track historical drift
- Measure governance compliance
- Communicate findings to stakeholders

---

# Decision

The platform shall implement a Configuration Governance and Delta Detection Framework.

The framework shall continuously evaluate actual system state against expected architectural state and identify meaningful differences ("deltas") between those representations.

The framework shall support automated discovery, validation, classification, storage, reporting, and notification of configuration differences.

The framework shall operate independently of application business logic and shall function as a governance capability across the SDLC.

---

# Architectural Principles

## Authoritative Sources

Each architectural concern shall maintain a single authoritative source of truth.

| Concern | Authoritative Source |
|----------|----------|
| Application Model | Entity Framework Core |
| Database Implementation | SQL Server |
| Security Model | RBAC Specification |
| Governance Standards | Architecture Documentation |
| Environment State | Deployed Resources |
| Reference Data Rules | Governance Catalog |

The framework shall compare authoritative sources rather than maintain duplicate ownership of the same information.

---

## Delta-Based Validation

The primary objective of the framework is not simply determining pass or fail status.

The primary objective is to:

1. Detect differences
2. Classify differences
3. Assess impact
4. Track over time
5. Communicate findings

Not all deltas represent failures.

Some deltas may represent:

- Planned releases
- Pending deployments
- Approved exceptions
- Transitional architecture states

Classification shall determine whether a delta represents an informational condition, warning condition, or governance violation.

---

# Delta Categories

The framework shall classify detected differences into defined categories.

## Schema Delta

Differences between Entity Framework definitions and deployed database objects.

Examples:

- Missing table
- Missing view
- Missing stored procedure
- Missing Entity Framework mapping
- Unexpected database object

---

## Security Delta

Differences between RBAC specifications and deployed permissions.

Examples:

- Missing permission
- Excessive permission
- Missing login
- Unauthorized role membership
- Unauthorized schema access

---

## Environment Delta

Differences between development, QA, staging, and production environments.

Examples:

- Missing deployment
- Version mismatch
- Schema inconsistency
- Configuration mismatch

---

## Reference Data Delta

Differences between approved reference data and deployed values.

Examples:

- Missing lookup rows
- Unexpected lookup rows
- Invalid status values
- Invalid configuration values

---

## Governance Delta

Violations of architectural or governance standards.

Examples:

- Naming standard violations
- Documentation compliance issues
- Missing audit controls
- Missing metadata definitions

---

## Deployment Delta

Differences resulting from incomplete or inconsistent deployments.

Examples:

- Pending migrations
- Partially deployed releases
- Missing deployment artifacts
- Environment synchronization failures

---

# Discovery and Validation

The framework shall support automated metadata discovery.

Discovery may include:

- Database schemas
- Tables
- Views
- Stored procedures
- Functions
- Roles
- Logins
- Permissions
- Entity Framework metadata
- Reference data
- Environment configuration

Discovered metadata shall be compared against expected architectural definitions.

Validation activities shall be executable and repeatable through automated testing and scheduled governance processes.

---

# Exception Management

Certain assets may require exclusion from governance validation.

Examples include:

- Legacy database objects
- External integration artifacts
- Vendor-managed components
- Transitional migration states

Approved exclusions shall be maintained through controlled governance mechanisms.

Examples may include:

```sql
audit.TestHarnessExclusion
```

or future governance catalog tables.

All exclusions must contain documented business justification.

Exclusions shall remain auditable and reviewable.

---

# Historical Tracking

Governance results shall be retained to support historical analysis.

Historical tracking enables:

- Trend analysis
- Audit support
- Compliance reporting
- Release readiness assessment
- Root-cause analysis
- Continuous improvement

The framework shall maintain historical snapshots of detected deltas whenever practical.

---

# Reporting and Analytics

Governance findings shall be reportable through enterprise reporting platforms.

Examples include:

- Power BI Dashboards
- Paginated Reports
- Daily Email Summaries
- Governance Scorecards
- Release Readiness Reports

Metrics may include:

- Open Delta Count
- Delta Resolution Rate
- Governance Compliance Percentage
- RBAC Compliance Percentage
- Environment Synchronization Percentage
- Reference Data Compliance Percentage

---

# Stakeholder Communication

Governance findings shall be communicated to relevant stakeholders based on the nature of the detected issue.

Potential audiences include:

- Development
- Quality Assurance
- Project Management
- Business Analysis
- Database Administration
- Security
- Operations

Communication mechanisms may include:

- Automated reports
- Dashboard alerts
- Scheduled summaries
- Governance reviews
- Release readiness meetings

---

# Consequences

## Positive

- Early detection of configuration drift
- Improved deployment visibility
- Improved security governance
- Better environment synchronization
- Enhanced audit readiness
- Historical governance analytics
- Greater stakeholder transparency
- Data-driven release planning

---

## Negative

- Additional governance infrastructure
- Additional metadata maintenance
- Increased reporting complexity
- Additional storage requirements
- Potential increase in operational monitoring responsibilities

---

# Related ADRs

- ADR-001: Database Choice
- ADR-011: Entity Framework Core Data Access Strategy
- ADR-013: Data Governance and Audit Standards
- ADR-015: Entity Framework Core Context Strategy

---

# Decision Summary

The organization shall implement a Configuration Governance and Delta Detection Framework that continuously discovers, validates, classifies, tracks, and reports differences between expected architectural state and actual deployed state. The framework shall provide visibility into schema drift, security drift, environment drift, deployment readiness, and governance compliance across the Software Development Lifecycle.
