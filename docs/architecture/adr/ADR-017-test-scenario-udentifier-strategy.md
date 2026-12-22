# ADR-017: Test Scenario Identifier Strategy

**Status:** Proposed
**Date:** 2026-12-22
**Project:** Fitness.TestHarness
**Decision:** Use sequential surrogate identifiers for test scenarios.

## 1. Context

The Fitness Test Harness requires stable, unique identifiers for test scenarios across catalog definitions, execution, result persistence, reporting, and future CI/CD integration.

The initial proof of concept includes 16 database test scenarios across four subcategories:

- TableValidation
- ColumnValidation
- PrimaryKeyValidation
- ForeignKeyValidation

The original numbering scheme assigned ranges such as 1001–1004 for TableValidation and 1101–1104 for ColumnValidation.

However, this approach embeds classification information within the identifier, duplicating information already represented by `Category` and `SubCategory`.

A consistent identifier strategy is required before expanding the Test Scenario Catalog.

## 2. Decision

**Adopt sequential integer surrogate identifiers for `TestScenarioId`.**

Each test scenario receives a unique integer identifier independent of its category, subcategory, execution order, or implementation.

The identifier represents the identity of the scenario, not its classification.

### 2.1 Identifier Rules

1. `TestScenarioId` must be unique across the entire Test Scenario Catalog.
2. Identifiers are assigned sequentially as new scenarios are registered.
3. Once assigned, an identifier must remain stable.
4. Deleted or retired scenario identifiers must never be reused.
5. Identifiers must not encode Category, SubCategory, or other business meaning.
6. `DisplayOrder` determines presentation order independently of `TestScenarioId`.
7. Identifiers must remain consistent across catalog definitions, execution records, and persisted test results.

### 2.2 Classification

Scenario classification remains explicitly defined through:

```csharp
TestScenarioCategory Category,
byte SubCategory
```

`Category` identifies the major testing classification.

`SubCategory` identifies the specific scenario type within that category.

The combination determines the appropriate scenario classification without relying on the numeric identifier.

### 2.3 Initial Identifier Assignment

The initial 16 database scenarios will receive identifiers as follows:

| TestScenarioId | SubCategory | Scenario |
|---|---|---|
| 1 | TableValidation | Table Exists |
| 2 | TableValidation | Table Missing |
| 3 | TableValidation | Incorrect Table Schema |
| 4 | TableValidation | Invalid Table Name |
| 5 | ColumnValidation | Column Definition Matches |
| 6 | ColumnValidation | Column Missing |
| 7 | ColumnValidation | Incorrect Column Data Type |
| 8 | ColumnValidation | Incorrect Column Nullability |
| 9 | PrimaryKeyValidation | Primary Key Valid |
| 10 | PrimaryKeyValidation | Primary Key Missing |
| 11 | PrimaryKeyValidation | Incorrect Primary Key Columns |
| 12 | PrimaryKeyValidation | Composite Primary Key |
| 13 | ForeignKeyValidation | Foreign Key Valid |
| 14 | ForeignKeyValidation | Foreign Key Missing |
| 15 | ForeignKeyValidation | Incorrect Foreign Key Reference |
| 16 | ForeignKeyValidation | Composite Foreign Key |

Future scenarios will receive the next available identifier regardless of Category or SubCategory.

## 3. Implementation

### 3.1 Catalog Definition

The existing `TestScenarioEntry` record retains:

```csharp
int TestScenarioId
```

No additional identifier abstraction is required.

### 3.2 Scenario Inputs

Each scenario input record retains its association with the catalog entry through `TestScenarioId`.

Example:

```csharp
new TableValidationInputs(
    TestScenarioId: 1,
    SchemaName: "dbo",
    TableName: "app_event"
)
```

### 3.3 Catalog Registration

The Test Scenario Catalog will use `TestScenarioId` as its dictionary key.

```csharp
public static readonly IReadOnlyDictionary<int, TestScenarioEntry> Entries;
```

The catalog must prevent duplicate identifiers.

New identifiers will be assigned during catalog maintenance rather than generated dynamically during test execution.

### 3.4 Database Persistence

When database persistence is implemented:

- `TestScenarioId` will be stored as SQL Server `int`.
- The scenario catalog will serve as the authoritative source of scenario identifiers.
- Execution results will reference the corresponding `TestScenarioId`.
- Execution identifiers will independently distinguish individual test runs.
- Database-generated identity values must not replace established catalog identifiers.

### 3.5 Validation

Catalog validation should verify:

1. Every scenario has a positive `TestScenarioId`.
2. No duplicate identifiers exist.
3. Every scenario input references its parent `TestScenarioId`.
4. Category and SubCategory contain valid values.
5. Previously assigned identifiers are not reassigned to different scenarios.

## 4. Alternatives Considered

### Option A: Structured Identifier Ranges

Assign numeric ranges based on scenario classification.

Example:

- 1001–1099: TableValidation
- 1101–1199: ColumnValidation
- 1201–1299: PrimaryKeyValidation
- 1301–1399: ForeignKeyValidation

**Rejected because:**

- Classification is already explicitly represented.
- Numeric ranges impose artificial capacity constraints.
- Reclassification may create identifier inconsistencies.
- Adding new categories or subcategories requires additional numbering conventions.
- Identifier maintenance becomes unnecessarily complex.

### Option B: Sequential Surrogate Identifiers

Assign each scenario the next available integer identifier.

**Selected because:**

- Identifiers remain independent of classification.
- New scenarios can be added without reserving ranges.
- Category and SubCategory remain authoritative.
- Database relationships and reporting remain straightforward.
- The approach supports incremental expansion.

## 5. Consequences

### Positive

- Simplifies catalog maintenance.
- Avoids duplicated classification information.
- Supports stable foreign-key relationships.
- Allows scenarios to be reclassified without changing their identifiers.
- Separates identity, classification, and presentation order.
- Supports future reporting and governance requirements.

### Negative

- Identifiers are not meaningful without consulting the catalog.
- Developers must check existing identifiers before assigning new ones.
- Sequential assignment requires coordination when multiple developers add scenarios concurrently.

### Mitigation

Catalog validation will detect duplicate identifiers and invalid scenario definitions.

The catalog will remain the authoritative registry for identifier assignment.

## 6. Future Considerations

The initial implementation uses statically assigned identifiers within the C# catalog.

If scenario registration eventually moves to a database or another centralized registry, identifier generation may be reconsidered.

Any future change must preserve existing identifiers and historical execution relationships.

## 7. Decision Summary

The Fitness Test Harness will use **sequential, globally unique, immutable integer identifiers** for individual test scenarios.

`TestScenarioId` identifies the scenario.

`Category` and `SubCategory` classify the scenario.

`DisplayOrder` determines presentation order.

Execution identifiers distinguish individual test runs.

This separation supports maintainability, relational integrity, and future reporting without introducing unnecessary identifier complexity.

---

**Draft note:** The ADR remains *Proposed* until approved. Once accepted, the 16 catalog entries should be renumbered from their original 1001–1304 ranges to IDs 1–16. The changes deliberately separate identifier assignment from scenario classification and preserve historical traceability.
