# November 25, 2026 — Data warehousing

### Operational stores, marts and refreshes

- OLTP supports operational transactions; OLAP supports analytical reporting.
- An **ODS (Operational Data Store)** is a central place to integrate current operational data before downstream use.
- A data mart limits the data to a particular subject/use case and can have its own scheduled refresh pipeline.
- Incremental loading brings new/changed records rather than repeatedly duplicating every old record.
- Bronze/silver/gold layers are used as an analogy: raw collected data, cleaned/integrated data, and curated business-ready data.

Clarifications: **CDC means Change Data Capture**, not "change dimension." It is distinct from Slowly Changing Dimensions. An ODS is not universally identical to a raw bronze landing zone, and the bronze/silver/gold mapping is an architectural pattern rather than a compulsory equivalence between products. Operational databases have no universal 10-day/one-month retention limit or MB/GB-only size limit. Warehouses can contain transformed, integrated data; they are not necessarily untouched raw archives.

### Warehouse components and data-mart types

A warehouse has three logical responsibilities:

| Component | Responsibility |
|---|---|
| Load manager | Extraction, preparation and loading |
| Warehouse manager | Managing stored data, transformations, indexes, aggregations, archiving and backups |
| Query manager | Scheduling/executing analytical queries and managing query resources |

These are conceptual component names, not necessarily three mandatory tools that must be installed.

Data-mart types:

- **Dependent:** sourced from an existing enterprise warehouse.
- **Independent:** sourced directly from operational/external systems without depending on an enterprise warehouse.
- **Hybrid:** combines warehouse and other source data.

### Facts, dimensions, grain, star and snowflake

A **fact table** represents observations/events at a declared **grain**—for example, one row per order item or one row per delivery attempt. It often contains dimension references and measured values. **Dimension tables** describe the context, such as customer, product, location or date.

An ID being numeric does not make it an aggregatable measure. A fact table can contain references and measures, and a warehouse can have many fact tables for different business processes. Factless fact tables are also possible.

The grain is a design statement about what **one stored row represents**. It does not change merely because a query filters/group-bys a different column. Declare the grain before selecting keys and measures so that totals are not accidentally double-counted.

| Schema | Structure | Main tradeoff |
|---|---|---|
| Star | Fact table directly related to comparatively denormalized dimensions | Simple queries and fewer joins, with some repeated descriptive values |
| Snowflake | Dimensions split into related normalized tables | More relationships/joins, potentially less repeated descriptive data |

A customer's current home location need not equal the location of every historical order. Keep the relationships that the business question actually needs; don't merge locations simply because both are called an address.

### Kimball, Inmon and hybrid approaches

Warehouse design approaches differ in their direction and emphasis:

| Approach | Direction | Main emphasis |
|---|---|---|
| Kimball | Bottom-up | Deliver dimensional business-process models incrementally, integrated through conformed dimensions |
| Inmon | Top-down | Build an integrated, normalized enterprise warehouse, then downstream marts |
| Hybrid | Combination | Combine an enterprise integration layer with suitable downstream dimensional marts |

The choice depends on time to value, budget, integration and reporting requirements. Kimball is not inherently a set of permanently disconnected departmental silos; conformed dimensions and consistent definitions are important to integration. Inmon does not mean never cleaning the warehouse data. Neither approach is universally the right choice for every organization.

### History management and late-arriving data

Slowly Changing Dimensions (SCD) describe strategies for managing changes to dimension records over time. SCD Types 1, 2 and 3 are history-management strategies.

A late-arriving dimension occurs when a fact arrives before its corresponding dimension record. Loading rules must account for the missing relationship.
