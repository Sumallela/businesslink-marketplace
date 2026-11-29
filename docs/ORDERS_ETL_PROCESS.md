# Orders Table: End-to-End ETL Process Documentation

**Document Version:** 1.0 | **Last Updated:** 2026-11-29 | **Environment:** BusinessLink Marketplace

---

## Table of Contents

1. [Overview](#overview)
2. [Source Data Specification](#source-data-specification)
3. [Target Schema](#target-schema)
4. [Extract Phase](#extract-phase)
5. [Transform Phase](#transform-phase)
6. [Validation Rules](#validation-rules)
7. [Load Phase](#load-phase)
8. [Audit & Monitoring](#audit--monitoring)
9. [Error Handling & Recovery](#error-handling--recovery)
10. [Operational Procedures](#operational-procedures)

---

## Overview

### Purpose

The orders table is the central fact table in the BusinessLink Marketplace data warehouse, capturing all order transactions from buyer organizations to suppliers. This ETL process ingests raw order data from CSV exports, cleanses and validates it according to business rules, and loads it into MySQL 8.4 with full audit trails for data quality tracking.

### Key Characteristics

| Property | Value |
|----------|-------|
| **Source Format** | CSV (UTF-8) |
| **Source File** | `data/orders.csv` |
| **Target Table** | `orders` |
| **Load Type** | Upsert (INSERT ON DUPLICATE KEY UPDATE) |
| **Batch Size** | 5,000 rows |
| **Dependency** | `buyer_organizations` (must be loaded first) |

### ETL Pipeline Flow

```
┌─────────────────────┐
│  data/orders.csv    │
│  (raw UTF-8 text)   │
└──────────┬──────────┘
           │
           ▼
    ┌─────────────────────┐
    │   EXTRACT PHASE     │
    │ • Read CSV          │
    │ • Standardize cols  │
    └──────────┬──────────┘
               │
               ▼
    ┌─────────────────────┐
    │  TRANSFORM PHASE    │
    │ • Type casting      │
    │ • Format fix-up     │
    │ • Null handling     │
    └──────────┬──────────┘
               │
               ▼
    ┌─────────────────────┐
    │ VALIDATION PHASE    │
    │ • Required columns  │
    │ • Key uniqueness    │
    │ • Type validity     │
    │ • FK integrity      │
    │ • Business rules    │
    │ • Chronology checks │
    └──────────┬──────────┘
               │
      ┌────────┴────────┐
      ▼                 ▼
  ┌────────┐        ┌──────────┐
  │ACCEPTED│        │ REJECTED │
  │ rows   │        │  rows    │
  └────┬───┘        └──────┬───┘
       │                   │
       ▼                   ▼
  ┌─────────────┐    ┌──────────────────┐
  │LOAD PHASE   │    │ rejects/        │
  │ • Upsert    │    │ orders_<run>.csv │
  │ • Batched   │    │ (audit trail)    │
  │ • Atomic    │    └──────────────────┘
  └────┬────────┘
       │
       ▼
  ┌──────────────────────┐
  │   DATABASE UPDATE    │
  │ • orders table       │
  │ • etl_load_log       │
  │ • etl_dq_flags       │
  └──────────────────────┘
```

---

## Source Data Specification

### File Details

| Property | Value |
|----------|-------|
| **File Name** | `orders.csv` |
| **Location** | `data/` (mounted into Docker at `/app/data`) |
| **Format** | Comma-separated values with quoted fields |
| **Encoding** | UTF-8 with optional BOM (automatically stripped) |
| **Line Endings** | LF (Unix) or CRLF (Windows) - both supported |
| **Header Row** | Yes (first row; column names are case-normalized to lowercase) |
| **Expected Size** | ~95K rows (from EDA baseline) |

### Source Column Names (as they appear in CSV)

| CSV Name | Normalized Name | Data Type | Notes |
|----------|-----------------|-----------|-------|
| `Order ID` | `order_id` | text | Primary key; never NULL; must be unique |
| `Customer Unique ID` | `buyer_org_id` | text | FK to buyer_organizations; required |
| `Order Status` | `order_status` | text | Values: 'pending', 'approved', 'shipped', 'delivered', 'cancelled'; required |
| `Order Purchase Date` | `order_purchase_timestamp` | timestamp | ISO8601 format; reference point for all other dates; required |
| `Order Approved Date` | `order_approved_at` | timestamp | ISO8601 format; must be ≥ purchase_timestamp or NULL |
| `Carrier Handoff Date` | `order_delivered_carrier_date` | timestamp | ISO8601 format; must be ≥ approved_at or NULL |
| `Customer Delivery Date` | `order_delivered_customer_date` | timestamp | ISO8601 format; must be ≥ carrier_date or NULL; required if status='delivered' |
| `Estimated Delivery Date` | `order_estimated_delivery_date` | timestamp | ISO8601 format; informational only; can be before actual delivery |

---

## Target Schema

### Table Definition

```sql
CREATE TABLE orders (
  order_id                       VARCHAR(100) PRIMARY KEY,
  buyer_org_id                   VARCHAR(100) NOT NULL,
  order_status                   VARCHAR(50) NOT NULL,
  order_purchase_timestamp       DATETIME NOT NULL,
  order_approved_at              DATETIME,
  order_delivered_carrier_date   DATETIME,
  order_delivered_customer_date  DATETIME,
  order_estimated_delivery_date  DATETIME,
  CONSTRAINT fk_orders_buyer FOREIGN KEY (buyer_org_id) 
    REFERENCES buyer_organizations(buyer_org_id),
  INDEX idx_orders_purchase_date (order_purchase_timestamp)
);
```

### Column Specifications

| Column | Type | Null | Key | Notes |
|--------|------|------|-----|-------|
| `order_id` | VARCHAR(100) | NO | PK | Unique identifier for each order; source: Order ID |
| `buyer_org_id` | VARCHAR(100) | NO | FK | References buyer_organizations; source: Customer Unique ID |
| `order_status` | VARCHAR(50) | NO | | Current status of the order |
| `order_purchase_timestamp` | DATETIME | NO | IDX | When buyer placed the order; indexed for range queries |
| `order_approved_at` | DATETIME | YES | | When supplier approved the order |
| `order_delivered_carrier_date` | DATETIME | YES | | When carrier picked up from supplier |
| `order_delivered_customer_date` | DATETIME | YES | | When buyer received the order |
| `order_estimated_delivery_date` | DATETIME | YES | | Promised delivery date (informational) |

---

## Extract Phase

### Process Steps

1. **File Access**: Locate `data/orders.csv` in the data directory

2. **Read CSV**: Use pandas with:
   - `dtype=str` - read everything as text to preserve leading zeros
   - `keep_default_na=False` - treat 'NA' and 'N/A' as literal strings, not null markers
   - `encoding='utf-8-sig'` - handle BOM automatically

3. **Column Normalization**: Convert all column names to lowercase with underscores:
   - Trim whitespace: `"Order ID "` → `"Order ID"`
   - Convert to lowercase: `"Order ID"` → `"order id"`
   - Replace non-word chars with underscores: `"order id"` → `"order_id"`
   - Strip leading/trailing underscores

4. **Return DataFrame**: All values as text strings; no type inference yet

### Code Reference

```python
# etl/load_data.py::read_csv()
def read_csv(path: Path) -> pd.DataFrame:
    df = pd.read_csv(path, dtype=str, keep_default_na=False, encoding="utf-8-sig")
    return standardize_columns(df)

# etl/clean.py::standardize_columns()
def standardize_columns(df: pd.DataFrame) -> pd.DataFrame:
    out = df.copy()
    out.columns = [re.sub(r"\W+", "_", str(c).strip().lower()).strip("_") 
                   for c in out.columns]
    return out
```

---

## Transform Phase

### Type Casting

Each column is cast to its target type with explicit handling of invalid values.

#### Column: `order_id`

**Type:** text

**Processing:**
- Trim leading/trailing whitespace
- Empty string → NULL
- No type validation

#### Column: `buyer_org_id`

**Type:** text

**Processing:**
- Trim leading/trailing whitespace
- Empty string → NULL
- No type validation

#### Column: `order_status`

**Type:** text

**Processing:**
- Trim leading/trailing whitespace
- Empty string → NULL
- No type validation at this stage (checked in validation phase)

#### Columns: All Timestamp Columns

**Type:** timestamp (DATETIME)

**Processing:**
- Accept ISO8601 format: `YYYY-MM-DD[T ]HH:MM:SS[.sss]`
- Accept date-only format: `YYYY-MM-DD` (time set to 00:00:00)
- Use pandas `to_datetime(..., errors='coerce', format='ISO8601')`
- Format output as: `YYYY-MM-DD HH:MM:SS`
- Invalid values marked as "bad"; handled during validation
- Empty/NULL values remain NULL (optional columns)

### Transform Logic Examples

```
# Valid transformations
"2023-10-15" → "2023-10-15 00:00:00"
"2023-10-15 14:30:45" → "2023-10-15 14:30:45"
"2023-10-15T14:30:45" → "2023-10-15 14:30:45"
"2023-10-15 14:30:45.123" → "2023-10-15 14:30:45"
NULL (empty cell) → NULL
"" (empty string) → NULL

# Invalid transformations (marked for rejection/flagging)
"October 15, 2023" → ERROR: cannot parse
"2023/10/15" → ERROR: not ISO8601
"13:45" → ERROR: no date component
"2023-13-45" → ERROR: invalid date
```

---

## Validation Rules

### Validation Framework

Validation is hierarchical: rows failing early checks (required fields, type validity) are rejected; rows passing validation but with quality issues are flagged.

### Reject Rules (Row fails validation; written to rejects file)

#### R1: Missing Primary Key

| Rule | Condition | Action | Reason |
|------|-----------|--------|--------|
| Missing `order_id` | `order_id IS NULL` | REJECT | Primary key is required; cannot insert a row without it |

#### R2: Duplicate Primary Key

| Rule | Condition | Action | Notes |
|------|-----------|--------|-------|
| Duplicate `order_id` within CSV | `order_id` appears more than once in the same file | REJECT (all but first) | MySQL DUPLICATE KEY UPDATE handles DB-level dupes; this catches file dupes |

#### R3: Missing Required Columns

| Column | Condition | Action | Reason |
|--------|-----------|--------|--------|
| `buyer_org_id` | NULL after cleaning (not just bad type) | REJECT | Schema NOT NULL; references must exist |
| `order_status` | NULL after cleaning | REJECT | Schema NOT NULL; order must have a status |
| `order_purchase_timestamp` | NULL after cleaning | REJECT | Schema NOT NULL; timestamp is the reference point for all other dates |

#### R4: Invalid Type Casting for Required/Key Columns

| Column | Invalid Input Example | Action | Reason |
|--------|----------------------|--------|--------|
| `order_purchase_timestamp` | "October 15, 2023" | REJECT | Column is required; type error → row cannot be loaded |
| `order_approved_at` | "October 15, 2023" | FLAG (not reject) | Column is optional; type error → NULL + data-quality flag |

#### R5: Foreign Key Integrity

| FK Column | References | Condition | Action |
|-----------|------------|-----------|--------|
| `buyer_org_id` | `buyer_organizations.buyer_org_id` | Value is not NULL but not found in parent table | REJECT |

> **FK Validation Logic:** Parent keys come from one of two sources:
> - If parent table was loaded in this run: use accepted rows from memory
> - Otherwise: query the database for all current parent keys

### Flag Rules (Row is loaded; data-quality note recorded)

#### F1: Chronology Violations (all 6 from EDA Table 15)

| Flag Name | Condition | Interpretation | Action |
|-----------|-----------|-----------------|--------|
| `order_approved_at_before_order_purchase_timestamp` | `approved_at < purchase_timestamp` (both present) | Order was "approved" before it was placed (data quality issue) | Load row; record flag in `etl_dq_flags` |
| `order_delivered_carrier_date_before_order_purchase_timestamp` | `carrier_date < purchase_timestamp` (both present) | Carrier picked up before order was placed | Load row; record flag |
| `order_delivered_customer_date_before_order_purchase_timestamp` | `customer_date < purchase_timestamp` (both present) | Customer received before order was placed | Load row; record flag |
| `order_delivered_carrier_date_before_order_approved_at` | `carrier_date < approved_at` (both present) | Carrier picked up before order was approved | Load row; record flag |
| `order_delivered_customer_date_before_order_approved_at` | `customer_date < approved_at` (both present) | Customer received before order was approved | Load row; record flag |
| `order_delivered_customer_date_before_order_delivered_carrier_date` | `customer_date < carrier_date` (both present) | Customer received before carrier picked up (should not happen) | Load row; record flag |

#### F2: Delivery Status Mismatch

| Flag Name | Condition | Interpretation | Action |
|-----------|-----------|-----------------|--------|
| `delivered_without_customer_date` | `order_status = 'delivered' AND order_delivered_customer_date IS NULL` | Order marked as delivered but no customer delivery date recorded | Load row; record flag for investigation |

---

## Load Phase

### Upsert Strategy

The ETL uses MySQL's `INSERT ... ON DUPLICATE KEY UPDATE` to allow re-runs of the same CSV without manual truncation.

### Load Process

1. **Build Row Tuples**: Convert each accepted DataFrame row to a tuple in column order

2. **Batch Rows**: Group into batches of 5,000 rows

3. **Generate SQL**: For each batch:

```sql
INSERT INTO orders (order_id, buyer_org_id, order_status, order_purchase_timestamp, 
                    order_approved_at, order_delivered_carrier_date, 
                    order_delivered_customer_date, order_estimated_delivery_date)
VALUES (%s, %s, %s, %s, %s, %s, %s, %s),
       (%s, %s, %s, %s, %s, %s, %s, %s),
       ...
AS new ON DUPLICATE KEY UPDATE
  buyer_org_id = new.buyer_org_id,
  order_status = new.order_status,
  order_purchase_timestamp = new.order_purchase_timestamp,
  order_approved_at = new.order_approved_at,
  order_delivered_carrier_date = new.order_delivered_carrier_date,
  order_delivered_customer_date = new.order_delivered_customer_date,
  order_estimated_delivery_date = new.order_estimated_delivery_date;
```

4. **Execute Batch**: Run the SQL with parameterized values; count affected rows

5. **Accumulate Results**: Sum affected rows across all batches

### Affected Rows Interpretation

| Scenario | MySQL Returned | Meaning |
|----------|----------------|---------|
| First load, 95K rows | 95,000 | All 95K rows inserted |
| Re-run same CSV | 0 | No changes (all columns matched existing rows); idempotent |
| Re-run with 1 row changed | 2 | That 1 row was updated (MySQL counts updates as 2: 1 for the check, 1 for the write) |
| Re-run with 1 new row | 1 | 1 new row inserted |

### Transaction Boundaries

- Each table's load is wrapped in a single transaction
- All batches for `orders` run in one transaction
- If any batch fails, the entire table's load is rolled back
- The ETL audit tables (`etl_load_log`, `etl_dq_flags`) are updated in the same transaction
- If this table's transaction is rolled back, the audit entry records `status=failed`

---

## Audit & Monitoring

### ETL Load Log

Every run creates a log entry in `etl_load_log`:

#### Table: `etl_load_log`

| Column | Type | Content |
|--------|------|---------|
| `run_id` | VARCHAR(20) PK | `YYYYMMDD_HHMMSS` timestamp of ETL start |
| `table_name` | VARCHAR(64) PK | "orders" |
| `source_file` | VARCHAR(255) | "orders.csv" |
| `rows_read` | INT | Total rows in CSV (before filtering) |
| `rows_loaded` | INT | Rows that passed validation and were inserted/updated |
| `rows_rejected` | INT | Rows that failed validation |
| `rows_flagged` | INT | Rows loaded but with data-quality flags |
| `status` | VARCHAR(10) | "ok" or "failed" |
| `message` | TEXT | Error details if failed; empty if ok |
| `started_at` | DATETIME | When this table's processing began |
| `finished_at` | DATETIME | When this table's processing completed |

#### Sample Log Entry

```
run_id              table_name  source_file  rows_read  rows_loaded  rows_rejected  rows_flagged  status  started_at           finished_at
20261129_143025     orders      orders.csv   95000      94956        44             238           ok      2026-11-29 14:30:25  2026-11-29 14:30:31
```

### Data Quality Flags

Every flagged row generates an entry in `etl_dq_flags`:

#### Table: `etl_dq_flags`

| Column | Type | Content |
|--------|------|---------|
| `run_id` | VARCHAR(20) | Reference to `etl_load_log.run_id` |
| `table_name` | VARCHAR(64) | "orders" |
| `record_key` | VARCHAR(255) | Primary key as pipe-separated string: `order_id` |
| `rule` | VARCHAR(100) | Flag rule name (see Flag Rules section) |
| `detail` | VARCHAR(255) | Optional additional context (mostly empty for orders) |

#### Sample Flag Entries

```
run_id          table_name  record_key  rule                                      detail
20261129_143025 orders      ORD-00001   order_approved_at_before_...               
20261129_143025 orders      ORD-00042   order_delivered_carrier_...                
20261129_143025 orders      ORD-00088   delivered_without_customer_date            
```

### Rejects File

Rows that fail validation are written to a CSV for manual review:

- **Path:** `rejects/orders_<run_id>.csv`
- **Format:** CSV with all original columns plus a `reason` column listing all rejection reasons for that row
- **Retention:** Kept indefinitely for audit; can be used to investigate and correct data at source
- **Example:** `rejects/orders_20261129_143025.csv`

### Monitoring Dashboard Query

To get a status summary for the latest run:

```sql
SELECT 
    table_name,
    rows_read,
    rows_loaded,
    rows_rejected,
    rows_flagged,
    ROUND(100.0 * rows_loaded / rows_read, 2) AS accept_pct,
    status,
    TIMESTAMPDIFF(SECOND, started_at, finished_at) AS duration_secs
FROM etl_load_log
WHERE run_id = (SELECT MAX(run_id) FROM etl_load_log)
  AND table_name = 'orders';
```

---

## Error Handling & Recovery

### Common Error Scenarios

#### Scenario 1: File Not Found

| Error | Cause | Recovery |
|-------|-------|----------|
| `FileNotFoundError: data/orders.csv` | File is missing or in wrong location | 1. Check file exists at `data/orders.csv`<br>2. Verify file permissions (readable)<br>3. Re-run ETL |

#### Scenario 2: Missing Required Column

| Error | Cause | Recovery |
|-------|-------|----------|
| `SchemaError: orders.csv: missing column(s) ['order_id']; found ['Order ID', ...]` | CSV header does not match the expected column name after normalization | 1. Check CSV header row case and spacing<br>2. Verify the CSV comes from the expected source<br>3. Consult Source Data Specification<br>4. Update CSV header or mapping as needed |

#### Scenario 3: Foreign Key Violation

| Error | Cause | Recovery |
|-------|-------|----------|
| Rows rejected with reason: `buyer_org_id not found in buyer_organizations` | An order references a buyer_org_id that does not exist in the buyer table | 1. Check the rejects file: `rejects/orders_<run_id>.csv`<br>2. Verify those buyer IDs are in the source buyer_organizations.csv<br>3. Load buyer_organizations first if not yet loaded<br>4. Add missing buyers or correct the order records<br>5. Re-run ETL |

#### Scenario 4: Parent Table Empty on FK Check

| Message | Cause | Recovery |
|---------|-------|----------|
| `WARNING: parent table buyer_organizations is empty - load it first` | FK validation queried the database and found no parent rows; the parent table may not have been loaded yet | 1. Load the dependency first: `python -m etl.load_data --table buyer_organizations`<br>2. Then re-run orders: `python -m etl.load_data --table orders` |

#### Scenario 5: Database Connection Failure

| Error | Cause | Recovery |
|-------|-------|----------|
| `pymysql.err.OperationalError: (2003, "Can't connect to MySQL server")` | Database is not running or not accessible | 1. Check if MySQL container is running: `docker ps`<br>2. Check logs: `docker logs <mysql-container>`<br>3. Verify connection config in `etl/config.py`<br>4. Restart container: `docker restart <container>`<br>5. Re-run ETL |

### Transaction Rollback Behavior

When an error occurs mid-load:

1. MySQL automatically rolls back the entire `orders` table's transaction
2. No partial data is left in `orders`
3. An entry is written to `etl_load_log` with `status=failed` and the error message
4. Earlier tables (already committed) remain intact
5. Later tables (not yet attempted) are skipped
6. No rejects file is written if validation failed before acceptance

### Rerunning After Failure

The ETL is fully re-runnable:

- Running `python -m etl.load_data` after a failed run will retry all tables in dependency order
- The upsert logic handles rows that may already be in the database from a prior successful partial run
- No special cleanup is needed; re-run as if it were the first time
- Each run generates a new `run_id` and log entry

---

## Operational Procedures

### Running the ETL

#### Full ETL (all tables)

```bash
cd /app  # or wherever the project is
python -m etl.load_data
```

**Output:** Table with counts for each table, then "Done. Next: python -m etl.reconcile"

#### Orders Table Only

```bash
python -m etl.load_data --table orders
```

**Prerequisite:** `buyer_organizations` must already be loaded

#### Orders + Re-run Same File (Idempotent)

```bash
python -m etl.load_data --table orders  # first run
# ... after reviewing results, re-run:
python -m etl.load_data --table orders  # affected rows = 0 (all matched)
```

#### Dry Run (Validate only, no writes)

```bash
python -m etl.load_data --dry-run --table orders
```

**Output:** Shows what would be loaded/rejected/flagged without touching the database

#### Full Truncate + Reload

```bash
python -m etl.load_data --truncate
```

**Warning:** Deletes ALL tables and reloads from scratch; not for quick re-runs

### Post-Load Validation

After running the ETL, check the data quality report:

```bash
python -m etl.reconcile
```

This runs unit tests to verify referential integrity, row counts, and other invariants.

### Monitoring & Alerting

#### Check Latest Run Status

```sql
SELECT run_id, table_name, rows_read, rows_loaded, rows_rejected, rows_flagged, status
FROM etl_load_log
WHERE table_name = 'orders'
ORDER BY run_id DESC
LIMIT 5;
```

#### Review Data Quality Flags

```sql
SELECT record_key, rule, detail, COUNT(*) as count
FROM etl_dq_flags
WHERE table_name = 'orders'
  AND run_id = (SELECT MAX(run_id) FROM etl_load_log WHERE table_name = 'orders')
GROUP BY rule
ORDER BY count DESC;
```

#### Inspect a Specific Flagged Row

```sql
-- Find the order with chronology issues
SELECT o.order_id, o.buyer_org_id, 
       o.order_purchase_timestamp,
       o.order_approved_at,
       o.order_delivered_carrier_date,
       o.order_delivered_customer_date
FROM orders o
JOIN etl_dq_flags f ON f.record_key = o.order_id
WHERE table_name = 'orders'
  AND rule = 'order_approved_at_before_order_purchase_timestamp'
LIMIT 1;
```

### Performance Tuning

#### Batch Size

**Current:** 5,000 rows per batch

**Trade-offs:**
- Larger batches = fewer round-trips to DB = faster overall
- Smaller batches = less memory, easier to retry if one batch fails
- For ~95K rows, 5,000 is a good balance; adjust in `etl/load_data.py::BATCH_SIZE` if needed

#### Index Usage

The `idx_orders_purchase_date` index on `order_purchase_timestamp` speeds up:

- Time-range queries: `WHERE order_purchase_timestamp BETWEEN ... AND ...`
- Reporting queries grouped by purchase period
- Not used during ETL load (sequential upsert is a table scan)

### Troubleshooting Checklist

**Before Each Run:**
- ✓ Verify `data/orders.csv` exists and is readable
- ✓ Confirm `buyer_organizations` table is populated (run if missing)
- ✓ Check MySQL is running: `docker ps`
- ✓ Run dry-run to catch schema issues early: `--dry-run`

**If ETL Fails:**
- ⚠ Check the error message in the terminal output
- ⚠ Review `etl_load_log` for the status and message
- ⚠ Check `rejects/orders_<run_id>.csv` if validation failed
- ⚠ Fix the issue (file, schema, data) and re-run
- ⚠ No manual cleanup needed; re-runs are safe

### Data Retention & Archive

- **Rejects files:** Kept indefinitely in `rejects/`; use for root-cause analysis
- **ETL logs:** Retained in `etl_load_log` for all runs; query to see history
- **Data in orders table:** Upsert preserves history; re-runs only update changed rows
- **Backup:** Database backups are managed separately (see team DevOps docs)

### Schedule & SLA

- **Current:** Manual runs by data engineer
- **Typical cadence:** Daily or as new data arrives
- **Runtime:** ~6-10 seconds for a full ETL with 95K rows (varies with disk/network)
- **Future:** Can be scheduled via cron or orchestration tool (Airflow, etc.)

---

## Contact & Support

For questions about this ETL process, refer to the team's data quality documentation or contact the data engineering team.
