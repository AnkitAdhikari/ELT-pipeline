# 🔄 ELT Pipeline: Snowflake + dbt + Airflow

A production-style ELT (Extract, Load, Transform) pipeline built on **Snowflake**, **dbt (data build tool)**, and **Apache Airflow** — transforming raw TPC-H sample data into clean, tested, analytics-ready fact tables.

---

## 🏗️ Architecture Overview

![dbt Lineage Graph](assets/lineage.png)

> Staging views → Intermediate models → `fct_orders` fact table

## 🛠️ Tech Stack

| Tool               | Purpose                                         |
| ------------------ | ----------------------------------------------- |
| **Snowflake**      | Cloud data warehouse — storage and compute      |
| **dbt Core**       | Data transformation, testing, and documentation |
| **Apache Airflow** | Pipeline orchestration and scheduling           |
| **dbt-utils**      | Surrogate key generation and utility macros     |

---

## 📁 Project Structure

```
snowflake_workshop/
├── models/
│   ├── staging/
│   │   ├── tpch_sources.yml          # Source definitions & schema tests
│   │   ├── stg_tpch_orders.sql       # Cleaned orders staging view
│   │   └── stg_tpch_line_items.sql   # Line items with surrogate key
│   └── marts/
│       ├── int_order_items.sql       # Joined orders + line items
│       ├── int_order_items_summary.sql # Aggregated per order
│       ├── fct_orders.sql            # Final fact table
│       └── generic_tests.yml         # Column-level data quality tests
├── macros/
│   └── pricing.sql                   # Reusable discount calculation macro
├── tests/
│   ├── fct_orders_discount.sql       # Singular test: no positive discounts
│   └── fct_orders_date_valid.sql     # Singular test: valid order date range
└── dbt_project.yml
```

---

## ⚙️ Setup & Configuration

### 1. Snowflake Environment

```sql
use role accountadmin;

create warehouse dbt_wh with warehouse_size='x-small';
create database if not exists dbt_db;
create role if not exists dbt_role;

grant role dbt_role to user <your_user>;
grant usage on warehouse dbt_wh to role dbt_role;
grant all on database dbt_db to role dbt_role;

use role dbt_role;
create schema if not exists dbt_db.dbt_schema;
```

### 2. dbt Profile (`dbt_project.yml`)

```yaml
models:
  snowflake_workshop:
    staging:
      materialized: view
      snowflake_warehouse: dbt_wh
    marts:
      materialized: table
      snowflake_warehouse: dbt_wh
```

Staging models are materialized as **views** (lightweight, no storage cost); mart models are materialized as **tables** (optimized for query performance).

---

## 🔄 Data Transformations

### Staging Layer

- Renames raw columns to consistent snake_case naming conventions
- Generates a **surrogate key** for line items using `dbt_utils.generate_surrogate_key` on `(l_orderkey, l_linenumber)`

### Macros (DRY Principle)

A reusable `discounted_amount` macro handles discount calculations across models:

```sql
{% macro discounted_amount(extended_price, discount_percentage, scale=2) %}
    (-1 * {{extended_price}} * {{discount_percentage}})::decimal(16, {{ scale }})
{% endmacro %}
```

### Fact Table (`fct_orders`)

The final `fct_orders` table joins orders with aggregated line item summaries, exposing:

- `gross_item_sales_amount` — total revenue per order
- `item_discount_amount` — total discounts applied per order

---

## ✅ Data Quality Tests

This project implements both **generic** and **singular** dbt tests to ensure data integrity.

### Generic Tests (`generic_tests.yml`)

| Column        | Test                                      |
| ------------- | ----------------------------------------- |
| `order_key`   | `unique`, `not_null`                      |
| `order_key`   | `relationships` back to `stg_tpch_orders` |
| `status_code` | `accepted_values`: `['P', 'O', 'F']`      |

### Singular Tests

| Test File                   | Assertion                                           |
| --------------------------- | --------------------------------------------------- |
| `fct_orders_discount.sql`   | No orders have a positive discount amount           |
| `fct_orders_date_valid.sql` | All order dates fall between `1990-01-01` and today |

Run all tests with:

```bash
dbt test
```

---

## 🚀 Running the Pipeline

```bash
# Install dependencies
pip install dbt-snowflake

# Install dbt packages
dbt deps

# Run all models
dbt run

# Execute data quality tests
dbt test

# Run + test together
dbt build
```

---

## 💡 Key Concepts Demonstrated

- **ELT pattern** — data is loaded into Snowflake first, then transformed in-warehouse using dbt
- **Layered data modeling** — staging → intermediate → marts for maintainability and clarity
- **DRY macros** — reusable Jinja SQL macros to eliminate repetition
- **Data testing** — both generic column-level tests and custom business-logic singular tests
- **Role-based access control** — Snowflake RBAC setup with least-privilege principles
- **Surrogate key generation** — using `dbt_utils` for composite key hashing

---

## 📊 Source Data

Uses Snowflake's built-in **TPC-H** sample dataset (`snowflake_sample_data.tpch_sf1`) — a standard benchmark dataset representing an order management system with ~1.5M orders and ~6M line items.

---

## 📝 License

MIT
