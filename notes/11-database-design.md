# November 24, 2026 — Database design

### Three levels of design

Approximately 11:30–21:40 explains that a project needs design decisions before table creation:

| Level | Main question | Useful output |
|---|---|---|
| Conceptual | What problem, entities and relationships does the business have? | Requirements and an ER diagram |
| Logical | What tables, attributes, keys, constraints and dependencies are needed? | Relational schema and data dictionary |
| Physical | How will the chosen database implement and serve that design? | Database-specific DDL, indexes and storage choices |

The class describes progressing from business requirements to an ER diagram, logical table design, and executable creation scripts. In practice, exact data types, indexing and storage details are often finalized at physical design; physical design is more than simply pressing Run on a script.

Design considerations discussed: requirements, transactional versus analytical workload, integrity constraints, performance, scale, security, naming/documentation and recovery. The trainer explicitly mentions meaningful names, **a data dictionary**, access roles, masking/encryption choices and backups. This is the concrete documentation/design work to bring into the project.

### Keys and dependencies

The key recap is approximately 21:45–24:05:

- A primary key is the chosen key that uniquely identifies a row and disallows nulls.
- A foreign key references an appropriate unique key in another or the same table.
- A natural key is derived from the business domain; a surrogate key is an added identifier.
- A composite key has more than one column.
- A candidate key is **any minimal set of columns capable of uniquely identifying a row**. There can be multiple candidate keys; choosing one makes it the primary key.

Do not assume a real-world phone number or email is always unique or immutable. Validate the business rules rather than relying on an example.

A functional dependency `A → B` means the same A value determines the same B value under the relation's rules. Dependencies, not an arbitrary desired number of tables, guide normalization.

### Normalization and anomalies

Approximately 24:40–49:00 works through a combined order/customer/restaurant/item table. Repeating customer details causes update anomalies; requiring an order before adding a restaurant causes insertion anomalies; deleting a last order can accidentally lose customer/restaurant facts.

| Form | Beginner interpretation |
|---|---|
| 1NF | Atomic values for the chosen domain and no repeating groups |
| 2NF | 1NF plus no partial dependency of a non-prime attribute on a proper subset of a candidate key |
| 3NF | Remove inappropriate transitive dependencies; formally, each nontrivial dependency has a superkey determinant or a prime dependent attribute |
| BCNF | Every determinant of a nontrivial functional dependency is a superkey |

Typical decomposition: Customers, Restaurants, Orders, Menu/Items, and OrderItems. An OrderItems row may use `(order_id, item_id)` only if the business guarantees one line per item per order; otherwise use an appropriate line identifier. A customer can have many orders, and an order can have many item lines. Foreign-key values can legitimately repeat; normalization does not mean that no value anywhere may repeat.

BCNF is not simply an instruction to turn every existing column into a primary key. Decompose where dependencies require it, preserving information and considering whether constraints remain enforceable.


### Denormalization and a complete design walkthrough

Approximately 50:20–66:30 compares normalized operational tables with deliberately denormalized analytical data, derived values, summaries and views. Denormalization may reduce query complexity at the cost of storage and update-management work; it is not automatically faster for every workload. A normal view stores a query definition, whereas a materialized view stores results that require refresh according to the database's behavior.

At approximately 56:25–66:30, the food-delivery design walkthrough starts with written business rules and questions the system must answer. It derives Customers, Addresses, Restaurants, MenuItems, DeliveryPartners, Orders and OrderItems, then defines keys and relationships. The example discusses retaining the price paid on an order even if the current menu price later changes. New requirements can lead to revised schemas; a database does not automatically report that a design violates every normalization rule.

The design should be documented with an ER diagram, table structures, a data dictionary and loading rules. Design the tables first, then perform transformations that match their names, types and constraints.

### OLTP, OLAP and warehouse architecture

Approximately 70:20–88:25:

| Concept | Purpose |
|---|---|
| OLTP — Online Transaction Processing | Support operational transactions and reliable inserts/updates/deletes plus operational reads |
| OLAP — Online Analytical Processing | Support analytical questions, historical comparisons, aggregations and reporting |
| Data warehouse | Integrate data from sources into a managed analytical repository |
| Data mart | Provide data focused on a business subject or department |

The architecture discussed is **sources → ETL → warehouse → optional data marts → BI/analytics/ML consumers**. Cloud warehouse products are mentioned as examples; their mention is not a requirement to open a paid account for this course project.

These are workload/design distinctions, not strict size categories. An operational database can be very large, a warehouse can store detailed facts, and a warehouse does not have to be one enormous table or merely a collection of separate databases. The class announces data-mart types and dimensional design for the next session.
