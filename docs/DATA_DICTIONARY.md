# BusinessLink Marketplace - Complete Data Dictionary

**Document Version:** 1.0 | **Last Updated:** 2026-12-13 | **Database:** MySQL 8.4

---

## Table of Contents

1. [Reference Data Tables](#reference-data-tables)
2. [Party Tables](#party-tables)
3. [Product Catalog Tables](#product-catalog-tables)
4. [Transaction Tables](#transaction-tables)
5. [Fulfillment & Feedback Tables](#fulfillment--feedback-tables)
6. [Audit & Logging Tables](#audit--logging-tables)
7. [Entity Relationship Diagram](#entity-relationship-diagram)
8. [Data Quality Guidelines](#data-quality-guidelines)

---

## Reference Data Tables

### 1. product_categories

**Purpose:** Master list of product categories used to classify products.

**Row Count:** 74 | **Source File:** `product_categories.csv` | **Updated:** Every ETL run

| Column Name | Type | Null | Key | Constraints | Description |
|---|---|---|---|---|---|
| `category_id` | VARCHAR(100) | NO | PK | | Unique identifier for the product category |
| `category_name_source` | VARCHAR(255) | YES | | | Category name in original language (Portuguese) |
| `category_name_english` | VARCHAR(255) | YES | | | Category name translated to English for analysis |

**Example Data:**
```
category_id | category_name_source | category_name_english
PC-001      | Beleza e Higiene     | Beauty & Personal Care
PC-002      | Eletrônicos          | Electronics
PC-003      | Moda e Acessórios    | Fashion & Accessories
```

**Relationships:**
- Referenced by: `products.category_id` (FK)

**Notes:**
- Used for product classification and reporting
- Some products may not have a category assigned (NULL)

---

### 2. postal_geolocation

**Purpose:** Geographic reference table mapping 5-digit postal code prefixes to cities, states, and coordinates.

**Row Count:** 19,015 | **Source File:** `postal_geolocation.csv` | **Updated:** Every ETL run

| Column Name | Type | Null | Key | Constraints | Description |
|---|---|---|---|---|---|
| `postal_code_prefix` | CHAR(5) | NO | PK | `REGEXP '^[0-9]{5}$'` | 5-digit postal code prefix (always padded to 5 digits) |
| `latitude` | DECIMAL(10,7) | YES | | `-90 to 90` | Geographic latitude coordinate (degrees) |
| `longitude` | DECIMAL(10,7) | YES | | `-180 to 180` | Geographic longitude coordinate (degrees) |
| `city` | VARCHAR(100) | YES | | | City name |
| `state` | CHAR(2) | YES | | | Brazilian state abbreviation (e.g., 'SP', 'RJ', 'MG') |

**Example Data:**
```
postal_code_prefix | latitude   | longitude  | city        | state
01001              | -23.550550 | -46.633309 | São Paulo   | SP
20040020           | -22.902067 | -43.209212 | Rio de Janeiro | RJ
30140071           | -19.916670 | -43.934890 | Belo Horizonte | MG
```

**Relationships:**
- Referenced by: `buyer_organizations`, `suppliers` (logical reference, not enforced)

**Constraints:**
- CHECK: `latitude BETWEEN -90 AND 90`
- CHECK: `longitude BETWEEN -180 AND 180`
- CHECK: `postal_code_prefix REGEXP '^[0-9]{5}$'`

**Notes:**
- Not all cities/coordinates are guaranteed to be present
- Some rows may have missing coordinates (NULL)
- Used for geographic analysis and mapping

---

## Party Tables

### 3. buyer_organizations

**Purpose:** Master list of organizations that purchase products through the marketplace.

**Row Count:** 96,096 | **Source File:** `buyer_organizations.csv` | **Updated:** Every ETL run

| Column Name | Type | Null | Key | Constraints | Description |
|---|---|---|---|---|---|
| `buyer_org_id` | VARCHAR(100) | NO | PK | | Unique identifier for the buyer organization |
| `buyer_org_name` | VARCHAR(255) | NO | | | Official name of the organization (required) |
| `industry` | VARCHAR(100) | YES | | | Industry classification (e.g., 'Manufacturing', 'Retail') |
| `organization_size` | VARCHAR(50) | YES | | `IN ('Micro','Small','Medium','Large')` | Organization size category |
| `city` | VARCHAR(100) | YES | | | City where organization is located |
| `state` | CHAR(2) | YES | | | Brazilian state abbreviation |
| `postal_code_prefix` | CHAR(5) | YES | | `REGEXP '^[0-9]{5}$'` | 5-digit postal code prefix |
| `latitude` | DECIMAL(10,7) | YES | | `-90 to 90` | Geographic latitude |
| `longitude` | DECIMAL(10,7) | YES | | `-180 to 180` | Geographic longitude |
| `source_customer_unique_id` | VARCHAR(100) | YES | | | Original ID from source system (for reconciliation) |

**Example Data:**
```
buyer_org_id | buyer_org_name       | industry       | organization_size | city       | state
BUYER-001    | Petrobras Supply Co  | Manufacturing  | Large             | Rio de Janeiro | RJ
BUYER-002    | LocalHardware Ltd    | Retail         | Small             | São Paulo  | SP
```

**Relationships:**
- Parent of: `orders.buyer_org_id` (FK)

**Constraints:**
- NOT NULL: `buyer_org_name`
- CHECK: `organization_size IN ('Micro','Small','Medium','Large')`
- CHECK: `latitude BETWEEN -90 AND 90`
- CHECK: `longitude BETWEEN -180 AND 180`
- CHECK: `postal_code_prefix REGEXP '^[0-9]{5}$'`

**Data Quality Flags:**
- `missing_coordinates`: When latitude or longitude is NULL

**Notes:**
- 268 rows flagged for missing geographic coordinates
- Key entity for order aggregation and analysis

---

### 4. suppliers

**Purpose:** Master list of suppliers (sellers) in the marketplace.

**Row Count:** 3,095 | **Source File:** `suppliers.csv` | **Updated:** Every ETL run

| Column Name | Type | Null | Key | Constraints | Description |
|---|---|---|---|---|---|
| `supplier_id` | VARCHAR(100) | NO | PK | | Unique identifier for the supplier |
| `supplier_name` | VARCHAR(255) | NO | | | Official name of the supplier (required) |
| `supplier_segment` | VARCHAR(100) | YES | | | Business segment (e.g., 'Wholesale', 'Manufacturing') |
| `supplier_size` | VARCHAR(50) | YES | | `IN ('Small','Medium','Large')` | Supplier size category (Note: no 'Micro' for suppliers) |
| `city` | VARCHAR(100) | YES | | | City where supplier is located |
| `state` | CHAR(2) | YES | | | Brazilian state abbreviation |
| `postal_code_prefix` | CHAR(5) | YES | | `REGEXP '^[0-9]{5}$'` | 5-digit postal code prefix |
| `latitude` | DECIMAL(10,7) | YES | | `-90 to 90` | Geographic latitude |
| `longitude` | DECIMAL(10,7) | YES | | `-180 to 180` | Geographic longitude |

**Example Data:**
```
supplier_id | supplier_name           | supplier_size | city      | state
SUPP-001    | Industrial Parts Co     | Large         | São Paulo | SP
SUPP-002    | Local Electronics Ltd   | Small         | Belo Horizonte | MG
```

**Relationships:**
- Parent of: `products.category_id` → `supplier_product_catalog.supplier_id` (FK)
- Parent of: `order_items.supplier_id` (FK)

**Constraints:**
- NOT NULL: `supplier_name`
- CHECK: `supplier_size IN ('Small','Medium','Large')`
- CHECK: `latitude BETWEEN -90 AND 90`
- CHECK: `longitude BETWEEN -180 AND 180`
- CHECK: `postal_code_prefix REGEXP '^[0-9]{5}$'`

**Data Quality Flags:**
- `missing_coordinates`: When latitude or longitude is NULL (7 rows)

**Notes:**
- Smaller set than buyers (more concentrated supply)
- 7 rows flagged for missing geographic data

---

## Product Catalog Tables

### 5. products

**Purpose:** Master product catalog with physical attributes and metadata.

**Row Count:** 32,951 | **Source File:** `products.csv` | **Updated:** Every ETL run

| Column Name | Type | Null | Key | Constraints | Description |
|---|---|---|---|---|---|
| `product_id` | VARCHAR(100) | NO | PK | | Unique identifier for the product |
| `category_id` | VARCHAR(100) | YES | FK | References `product_categories` | Product category classification |
| `source_name_length` | INT | YES | | `>= 0` | Character length of product name in source (metadata) |
| `source_description_length` | INT | YES | | `>= 0` | Character length of product description in source (metadata) |
| `photo_count` | INT | YES | | `>= 0` | Number of product photos in the source |
| `weight_g` | DECIMAL(10,2) | YES | | `>= 0` | Weight in grams |
| `length_cm` | DECIMAL(10,2) | YES | | `>= 0` | Length in centimeters |
| `height_cm` | DECIMAL(10,2) | YES | | `>= 0` | Height in centimeters |
| `width_cm` | DECIMAL(10,2) | YES | | `>= 0` | Width in centimeters |

**Example Data:**
```
product_id | category_id | weight_g | length_cm | height_cm | width_cm | photo_count
PROD-001   | PC-002      | 500.00   | 15.5      | 10.2      | 8.3      | 3
PROD-002   | PC-001      | 250.00   | 12.0      | 8.0       | 6.5      | 2
```

**Relationships:**
- Parent of: `supplier_product_catalog.product_id` (FK)
- Parent of: `order_items.product_id` (FK)
- Child of: `product_categories.category_id` (FK)

**Constraints:**
- CHECK: All dimensions and counts `>= 0`

**Data Quality Flags:**
- `missing_category`: When `category_id` IS NULL (some products unclassified)
- `missing_name_description_photo`: When photo_count IS NULL
- `missing_weight_or_dimensions`: When any dimension (weight_g, length_cm, height_cm, width_cm) IS NULL
- `zero_weight_g`: When weight_g = 0 (suspicious)

**Notes:**
- 616 rows have data quality flags (mostly missing dimensions or category)
- Dimensions are purely informational (not all products have complete measurements)
- Used for product filtering, sorting, and logistics calculations

---

### 6. supplier_product_catalog

**Purpose:** Catalog linking suppliers to products with pricing and availability information.

**Row Count:** 34,448 | **Source File:** `supplier_product_catalog.csv` | **Updated:** Every ETL run

| Column Name | Type | Null | Key | Constraints | Description |
|---|---|---|---|---|---|
| `catalog_id` | VARCHAR(100) | NO | PK | | Unique identifier for this catalog listing |
| `supplier_id` | VARCHAR(100) | NO | FK | References `suppliers` | Supplier selling this product |
| `product_id` | VARCHAR(100) | NO | FK | References `products` | The product being listed |
| `list_price_brl` | DECIMAL(12,2) | YES | | `>= 0` | List price in Brazilian Real |
| `availability_status` | VARCHAR(50) | YES | | | Availability status (e.g., 'available', 'out_of_stock', 'discontinued') |
| `quantity_available` | INT | YES | | `>= 0` | Current quantity in stock |
| `listing_status` | VARCHAR(50) | YES | | | Listing status (e.g., 'active', 'inactive', 'paused') |
| `historical_order_item_count` | INT | YES | | `>= 0` | Total items of this product ordered from this supplier |
| `currency` | CHAR(3) | NO | | `= 'BRL'` | Currency code (always BRL) |
| `price_basis` | VARCHAR(255) | YES | | | Basis for pricing (e.g., 'list_price', 'wholesale', 'bulk_discount') |

**Example Data:**
```
catalog_id | supplier_id | product_id | list_price_brl | availability_status | quantity_available | historical_order_item_count
CAT-001    | SUPP-001    | PROD-001   | 1250.00        | available          | 150                | 1245
CAT-002    | SUPP-002    | PROD-002   | 350.50         | available          | 500                | 3421
```

**Relationships:**
- Parent of: `order_items.catalog_id` (composite FK with supplier_id, product_id)
- Child of: `suppliers.supplier_id` (FK)
- Child of: `products.product_id` (FK)

**Constraints:**
- NOT NULL: `supplier_id`, `product_id`, `currency`
- CHECK: `list_price_brl >= 0`
- CHECK: `quantity_available >= 0`
- CHECK: `historical_order_item_count >= 0`
- CHECK: `currency = 'BRL'`
- UNIQUE: (supplier_id, product_id) - each supplier lists each product only once
- UNIQUE: (catalog_id, supplier_id, product_id) - for FK referencing

**Notes:**
- No data quality flags
- Central linking table between suppliers and products
- Historical order count provides popularity metric

---

## Transaction Tables

### 7. orders

**Purpose:** Core fact table capturing all purchase orders placed by buyers.

**Row Count:** 99,441 | **Source File:** `orders.csv` | **Updated:** Every ETL run

| Column Name | Type | Null | Key | Constraints | Description |
|---|---|---|---|---|---|
| `order_id` | VARCHAR(100) | NO | PK | | Unique identifier for the order |
| `buyer_org_id` | VARCHAR(100) | NO | FK | References `buyer_organizations` | Organization that placed the order |
| `order_status` | VARCHAR(50) | NO | | | Current status of the order |
| `order_purchase_timestamp` | DATETIME | NO | IDX | | When buyer submitted the order (reference point for all dates) |
| `order_approved_at` | DATETIME | YES | | | When supplier approved the order |
| `order_delivered_carrier_date` | DATETIME | YES | | | When carrier picked up from supplier |
| `order_delivered_customer_date` | DATETIME | YES | | | When buyer received the order |
| `order_estimated_delivery_date` | DATETIME | YES | | | Promised/estimated delivery date |

**Example Data:**
```
order_id  | buyer_org_id | order_status | order_purchase_timestamp | order_approved_at      | order_delivered_customer_date
ORD-001   | BUYER-001    | delivered    | 2023-01-15 10:30:00     | 2023-01-15 11:00:00   | 2023-01-20 15:45:00
ORD-002   | BUYER-002    | pending      | 2023-01-16 14:20:00     | NULL                  | NULL
```

**Relationships:**
- Parent of: `order_items.order_id` (FK)
- Parent of: `payments.order_id` (FK)
- Parent of: `reviews.order_id` (FK)
- Parent of: `order_deliveries.order_id` (FK)
- Child of: `buyer_organizations.buyer_org_id` (FK)

**Indexes:**
- PRIMARY KEY on `order_id`
- INDEX on `order_purchase_timestamp` (for time-range queries)

**Data Quality Flags (1,617 rows flagged):**
- `order_approved_at_before_order_purchase_timestamp`: Approval before placement
- `order_delivered_carrier_date_before_order_purchase_timestamp`: Carrier pickup before placement
- `order_delivered_customer_date_before_order_purchase_timestamp`: Delivery before placement
- `order_delivered_carrier_date_before_order_approved_at`: Carrier pickup before approval
- `order_delivered_customer_date_before_order_approved_at`: Delivery before approval
- `order_delivered_customer_date_before_order_delivered_carrier_date`: Delivery before pickup
- `delivered_without_customer_date`: Status='delivered' but no customer delivery date

**Order Status Values:**
- `pending` - Order placed, awaiting supplier approval
- `approved` - Supplier approved the order
- `shipped` - Order in transit
- `delivered` - Order received by buyer
- `cancelled` - Order cancelled before delivery

**Notes:**
- Reference point for all order dates
- 1,617 rows with chronology issues (data quality concerns)
- Used for revenue analysis, fulfillment tracking, and performance metrics

---

### 8. order_items

**Purpose:** Detail lines within each order, specifying products and quantities.

**Row Count:** 112,650 | **Source File:** `order_items.csv` | **Updated:** Every ETL run

| Column Name | Type | Null | Key | Constraints | Description |
|---|---|---|---|---|---|
| `order_line_id` | VARCHAR(100) | NO | PK | | Unique identifier for this order line |
| `order_id` | VARCHAR(100) | NO | FK | References `orders` | Order this line belongs to |
| `order_item_id` | INT | NO | | `>= 1` | Sequence number within the order (1st item, 2nd item, etc.) |
| `catalog_id` | VARCHAR(100) | NO | FK | References `supplier_product_catalog` | Specific supplier product listing |
| `supplier_id` | VARCHAR(100) | NO | FK | References `suppliers` | Supplier for this line item |
| `product_id` | VARCHAR(100) | NO | FK | References `products` | Product in this line item |
| `shipping_limit_date` | DATETIME | YES | | | Deadline for supplier to ship |
| `item_price_brl` | DECIMAL(12,2) | NO | | `>= 0` | Unit price of item in BRL |
| `freight_value_brl` | DECIMAL(12,2) | NO | | `>= 0` | Freight/shipping charge for this line in BRL |
| `currency` | CHAR(3) | NO | | `= 'BRL'` | Currency code (always BRL) |

**Example Data:**
```
order_line_id | order_id | order_item_id | catalog_id | supplier_id | product_id | item_price_brl | freight_value_brl
LINE-001      | ORD-001  | 1             | CAT-001    | SUPP-001    | PROD-001   | 1250.00        | 50.00
LINE-002      | ORD-001  | 2             | CAT-002    | SUPP-002    | PROD-002   | 350.50         | 25.00
```

**Relationships:**
- Parent of: (none, leaf table)
- Child of: `orders.order_id` (FK)
- Child of: `supplier_product_catalog` (composite FK: catalog_id, supplier_id, product_id)
- Child of: `suppliers.supplier_id` (FK)
- Child of: `products.product_id` (FK)

**Constraints:**
- NOT NULL: All columns except shipping_limit_date
- CHECK: `order_item_id >= 1`
- CHECK: `item_price_brl >= 0`
- CHECK: `freight_value_brl >= 0`
- CHECK: `currency = 'BRL'`
- UNIQUE: (order_id, order_item_id) - each sequence number is unique within an order

**Data Quality Flags (383 rows):**
- Type casting errors on optional columns set to NULL

**Notes:**
- Multiple items can be in a single order
- `order_item_id` is sequence number, NOT quantity
- Freight value may be apportioned at line level
- Used for order detail analysis, revenue breakdown by supplier

---

### 9. payments

**Purpose:** Payment transactions for orders, allowing for split payments and installments.

**Row Count:** 103,886 | **Source File:** `payments.csv` | **Updated:** Every ETL run

| Column Name | Type | Null | Key | Constraints | Description |
|---|---|---|---|---|---|
| `payment_id` | VARCHAR(100) | NO | PK | | Unique identifier for this payment transaction |
| `order_id` | VARCHAR(100) | NO | FK | References `orders` | Order this payment is for |
| `payment_sequential` | INT | NO | | `>= 1` | Sequence number for payments on this order (1st payment, 2nd payment, etc.) |
| `payment_type` | VARCHAR(50) | NO | | | Payment method (e.g., 'credit_card', 'wire_transfer', 'invoice') |
| `payment_installments` | INT | YES | | `>= 0` | Number of installments (if split payment) |
| `payment_amount_brl` | DECIMAL(12,2) | NO | | `>= 0` | Payment amount in BRL |

**Example Data:**
```
payment_id | order_id | payment_sequential | payment_type   | payment_installments | payment_amount_brl
PAY-001    | ORD-001  | 1                  | credit_card    | 3                    | 450.00
PAY-002    | ORD-001  | 2                  | wire_transfer  | 0                    | 450.00
```

**Relationships:**
- Parent of: (none, leaf table)
- Child of: `orders.order_id` (FK)

**Constraints:**
- NOT NULL: `order_id`, `payment_sequential`, `payment_type`, `payment_amount_brl`
- CHECK: `payment_sequential >= 1`
- CHECK: `payment_installments >= 0`
- CHECK: `payment_amount_brl >= 0`
- UNIQUE: (order_id, payment_sequential) - each sequence is unique within an order

**Data Quality Flags (14 rows):**
- Minor data quality issues on optional columns

**Payment Types:**
- `credit_card` - Credit card payment
- `wire_transfer` - Bank wire/transfer
- `invoice` - Invoice/billing
- `debit_card` - Debit card

**Notes:**
- Orders may have multiple payment transactions
- Payments may be split across multiple installments
- Sum of all payments for an order may differ from order total (discounts, promotions)
- Used for cash flow analysis, payment method trends

---

## Fulfillment & Feedback Tables

### 10. reviews

**Purpose:** Customer reviews and ratings for completed orders.

**Row Count:** 99,224 | **Source File:** `reviews.csv` | **Updated:** Every ETL run

| Column Name | Type | Null | Key | Constraints | Description |
|---|---|---|---|---|---|
| `review_id` | VARCHAR(100) | NO | PK* | | Unique identifier for the review (non-unique in source) |
| `order_id` | VARCHAR(100) | NO | PK* | | Order being reviewed |
| `review_score` | INT | NO | | `1 to 5` | Rating score (1=very dissatisfied, 5=very satisfied) |
| `review_comment_title` | TEXT | YES | | | Review title/headline |
| `review_comment_message` | TEXT | YES | | | Review message/body |
| `review_creation_date` | DATETIME | YES | | | When review was written |
| `review_answer_timestamp` | DATETIME | YES | | | When seller responded (if applicable) |

**Primary Key:** Composite (review_id, order_id) - review_id repeats in source data

**Example Data:**
```
review_id | order_id | review_score | review_comment_title | review_creation_date | review_answer_timestamp
REV-001   | ORD-001  | 5            | Excellent product!   | 2023-01-25 09:30:00  | 2023-01-25 14:00:00
REV-002   | ORD-002  | 3            | Average quality      | 2023-01-26 11:15:00  | NULL
```

**Relationships:**
- Parent of: (none, leaf table)
- Child of: `orders.order_id` (FK)

**Constraints:**
- CHECK: `review_score BETWEEN 1 AND 5`

**Data Quality Flags (1,603 rows):**
- Type casting errors on optional text/timestamp columns

**Review Score Distribution:**
- 1 = Very Dissatisfied
- 2 = Dissatisfied
- 3 = Neutral
- 4 = Satisfied
- 5 = Very Satisfied

**Notes:**
- Not all orders have reviews
- Composite primary key because review_id repeats in source
- Used for customer satisfaction analysis, seller ratings, feedback trends
- Seller response indicates engagement level

---

### 11. order_deliveries

**Purpose:** Delivery status and tracking information for completed orders (denormalized from orders table).

**Row Count:** 99,441 | **Source File:** `order_deliveries.csv` | **Updated:** Every ETL run

| Column Name | Type | Null | Key | Constraints | Description |
|---|---|---|---|---|---|
| `order_id` | VARCHAR(100) | NO | PK | References `orders` | Order being delivered |
| `order_status` | VARCHAR(50) | NO | | | Current delivery status |
| `order_delivered_carrier_date` | DATETIME | YES | | | Date carrier picked up from supplier |
| `order_delivered_customer_date` | DATETIME | YES | | | Date customer received order |
| `order_estimated_delivery_date` | DATETIME | YES | | | Estimated delivery date (promise) |
| `delivery_record_basis` | VARCHAR(255) | YES | | | Source or basis of delivery record |

**Example Data:**
```
order_id | order_status | order_delivered_carrier_date | order_delivered_customer_date | order_estimated_delivery_date | delivery_record_basis
ORD-001  | delivered    | 2023-01-16 08:00:00         | 2023-01-20 15:45:00          | 2023-01-21 00:00:00         | carrier_tracking
ORD-002  | pending      | NULL                        | NULL                         | 2023-01-25 00:00:00         | system_estimate
```

**Relationships:**
- Child of: `orders.order_id` (FK)

**Constraints:**
- PRIMARY KEY on `order_id`

**Notes:**
- Denormalized copy of delivery-related fields from `orders` table
- Provides direct access to delivery information without joining
- 1:1 relationship with orders
- Status values same as `orders.order_status`

---

## Audit & Logging Tables

### 12. etl_load_log

**Purpose:** Audit trail of all ETL runs, tracking what was loaded, what failed, and data quality metrics.

**Row Count:** Grows with each ETL execution | **Source:** Generated by ETL pipeline

| Column Name | Type | Null | Key | Description |
|---|---|---|---|---|
| `run_id` | VARCHAR(20) | NO | PK | Timestamp of ETL start (YYYYMMDD_HHMMSS) |
| `table_name` | VARCHAR(64) | NO | PK | Name of the table being loaded |
| `source_file` | VARCHAR(255) | YES | | Source CSV file name |
| `rows_read` | INT | YES | | Total rows in CSV file |
| `rows_loaded` | INT | YES | | Rows that passed validation and were inserted/updated |
| `rows_rejected` | INT | YES | | Rows that failed validation |
| `rows_flagged` | INT | YES | | Rows loaded but marked with data quality flags |
| `status` | VARCHAR(10) | NO | | 'ok' = successful, 'failed' = error occurred |
| `message` | TEXT | YES | | Error message if status='failed' |
| `started_at` | DATETIME | NO | | When table's load began |
| `finished_at` | DATETIME | YES | | When table's load completed |

**Example Data:**
```
run_id          | table_name | rows_read | rows_loaded | rows_rejected | rows_flagged | status | started_at           | finished_at
20261214_031751 | orders     | 99441     | 99441       | 0             | 1617         | ok     | 2026-12-14 03:17:51  | 2026-12-14 03:18:11
```

**Useful Queries:**
```sql
-- Latest ETL run summary
SELECT run_id, table_name, rows_read, rows_loaded, rows_rejected, rows_flagged, status
FROM etl_load_log
WHERE run_id = (SELECT MAX(run_id) FROM etl_load_log)
ORDER BY table_name;

-- Failed loads
SELECT * FROM etl_load_log WHERE status = 'failed' ORDER BY run_id DESC;

-- Data quality trend
SELECT run_id, table_name, 
       ROUND(100.0 * rows_loaded / rows_read, 2) AS accept_pct,
       rows_flagged
FROM etl_load_log
WHERE table_name = 'orders'
ORDER BY run_id DESC
LIMIT 10;
```

---

### 13. etl_dq_flags

**Purpose:** Detailed data quality flags for rows that were loaded but have quality concerns.

**Row Count:** Grows with each ETL execution | **Source:** Generated by ETL pipeline

| Column Name | Type | Null | Key | Description |
|---|---|---|---|---|
| `run_id` | VARCHAR(20) | NO | | Timestamp of ETL run (YYYYMMDD_HHMMSS) |
| `table_name` | VARCHAR(64) | NO | | Name of table containing the flagged row |
| `record_key` | VARCHAR(255) | NO | | Primary key value(s) of the flagged row |
| `rule` | VARCHAR(100) | NO | | Name of the data quality rule that was violated |
| `detail` | VARCHAR(255) | YES | | Additional context or column name involved |

**Index:**
- INDEX on (table_name, rule) - for aggregating by rule

**Example Data:**
```
run_id          | table_name | record_key | rule                                      | detail
20261214_031751 | orders     | ORD-00001  | order_approved_at_before_...              | (empty)
20261214_031751 | products   | PROD-00042 | invalid_int_set_to_null                   | photo_count
```

**Useful Queries:**
```sql
-- Summary of data quality issues
SELECT table_name, rule, COUNT(*) as count
FROM etl_dq_flags
WHERE run_id = (SELECT MAX(run_id) FROM etl_load_log)
GROUP BY table_name, rule
ORDER BY count DESC;

-- Detailed view of flagged rows
SELECT o.order_id, o.buyer_org_id, f.rule
FROM orders o
JOIN etl_dq_flags f ON f.record_key = o.order_id
WHERE f.table_name = 'orders'
  AND f.run_id = (SELECT MAX(run_id) FROM etl_load_log WHERE table_name = 'orders')
  AND f.rule = 'order_approved_at_before_order_purchase_timestamp'
LIMIT 10;
```

---

## Entity Relationship Diagram

```
┌──────────────────────────────────────────────────────────────────┐
│                        REFERENCE DATA                            │
├──────────────────────────────────────────────────────────────────┤
│
│  product_categories                    postal_geolocation
│  ├─ category_id (PK)                   ├─ postal_code_prefix (PK)
│  ├─ category_name_source               ├─ latitude
│  └─ category_name_english              ├─ longitude
│                                        ├─ city
│                                        └─ state
│
├──────────────────────────────────────────────────────────────────┤
│                          PARTIES                                 │
├──────────────────────────────────────────────────────────────────┤
│
│  buyer_organizations                   suppliers
│  ├─ buyer_org_id (PK)                  ├─ supplier_id (PK)
│  ├─ buyer_org_name                     ├─ supplier_name
│  ├─ industry                           ├─ supplier_segment
│  ├─ organization_size                  ├─ supplier_size
│  ├─ city, state, postal_code_prefix    ├─ city, state, postal_code_prefix
│  ├─ latitude, longitude                ├─ latitude, longitude
│  └─ source_customer_unique_id          └─ (location reference)
│
├──────────────────────────────────────────────────────────────────┤
│                       PRODUCT CATALOG                            │
├──────────────────────────────────────────────────────────────────┤
│
│         products ◄────── product_categories
│         ├─ product_id (PK)
│         ├─ category_id (FK)
│         └─ weight_g, dimensions, photo_count
│            │
│            │
│            ▼
│    supplier_product_catalog
│    ├─ catalog_id (PK)
│    ├─ supplier_id (FK)  ◄────── suppliers
│    ├─ product_id (FK)
│    ├─ list_price_brl
│    ├─ availability_status
│    ├─ quantity_available
│    └─ historical_order_item_count
│
├──────────────────────────────────────────────────────────────────┤
│                       TRANSACTIONS                               │
├──────────────────────────────────────────────────────────────────┤
│
│         orders  ◄────────── buyer_organizations
│         ├─ order_id (PK)
│         ├─ buyer_org_id (FK)
│         ├─ order_status
│         ├─ order_purchase_timestamp (IDX)
│         ├─ order_approved_at
│         ├─ order_delivered_carrier_date
│         ├─ order_delivered_customer_date
│         └─ order_estimated_delivery_date
│            │
│    ┌───────┼───────┐
│    │       │       │
│    ▼       ▼       ▼
│  order_items    payments    reviews
│  ├─ order_line_id   ├─ payment_id    ├─ review_id
│  ├─ order_id (FK)   ├─ order_id (FK) ├─ order_id (FK)
│  ├─ catalog_id (FK) ├─ payment_type  ├─ review_score
│  ├─ supplier_id (FK)├─ payment_amount├─ review_comment_*
│  ├─ product_id (FK) └─ installments  └─ review_dates
│  ├─ item_price_brl
│  └─ freight_value_brl
│
│         order_deliveries  ◄─── orders (1:1)
│         ├─ order_id (PK)
│         ├─ order_status
│         ├─ delivery dates
│         └─ delivery_record_basis
│
├──────────────────────────────────────────────────────────────────┤
│                       AUDIT & LOGGING                            │
├──────────────────────────────────────────────────────────────────┤
│
│  etl_load_log                 etl_dq_flags
│  ├─ run_id (PK)               ├─ run_id
│  ├─ table_name (PK)           ├─ table_name
│  ├─ source_file               ├─ record_key
│  ├─ rows_read/loaded/rejected ├─ rule
│  ├─ rows_flagged              └─ detail
│  ├─ status
│  └─ started_at, finished_at
│
└──────────────────────────────────────────────────────────────────┘
```

---

## Data Quality Guidelines

### Guidelines by Table

| Table | Quality Target | Comments |
|-------|---|---|
| **product_categories** | 100% acceptance | Small reference table; no flags expected |
| **postal_geolocation** | 100% acceptance | Reference data; complete and clean |
| **buyer_organizations** | ~99.7% | 268 flags for missing coordinates (acceptable) |
| **suppliers** | ~99.8% | 7 flags for missing coordinates (acceptable) |
| **products** | ~98.1% | 616 flags (missing dimensions, categories, photos) |
| **supplier_product_catalog** | 100% acceptance | 0 flags; well-validated |
| **orders** | ~98.4% | 1,617 chronology flags (requires investigation) |
| **order_items** | ~99.7% | 383 flags (minor type issues) |
| **payments** | ~99.99% | 14 flags (excellent) |
| **reviews** | ~98.4% | 1,603 flags (mostly type issues on optional fields) |
| **order_deliveries** | 100% acceptance | 0 flags; derived from orders |

### Critical Data Issues to Monitor

1. **Chronology Violations (Orders):** 1,617 rows where delivery dates predate order placement
   - Action: Investigate with order and payment teams
   - Impact: Affects fulfillment metrics and analytics

2. **Missing Coordinates:** 275 rows (organizations + suppliers)
   - Action: Complete geographic data for location-based analytics
   - Impact: Limits geographic heat mapping and logistics optimization

3. **Missing Product Attributes:** 616 rows
   - Action: Enrich product master data
   - Impact: Affects inventory management and customer search

### Monthly Data Quality Checklist

- [ ] Review latest ETL run summary in `etl_load_log`
- [ ] Identify any rows with status = 'failed'
- [ ] Analyze trend in `rows_flagged` across tables
- [ ] Investigate increase in flags for critical tables (orders, order_items)
- [ ] Export `rejects/` directory for manual review
- [ ] Update data source systems to fix quality issues
- [ ] Document changes and improvements

---

## SQL Queries for Common Analysis

### Record Count by Table

```sql
SELECT 'product_categories' as table_name, COUNT(*) as count FROM product_categories
UNION ALL SELECT 'postal_geolocation', COUNT(*) FROM postal_geolocation
UNION ALL SELECT 'buyer_organizations', COUNT(*) FROM buyer_organizations
UNION ALL SELECT 'suppliers', COUNT(*) FROM suppliers
UNION ALL SELECT 'products', COUNT(*) FROM products
UNION ALL SELECT 'supplier_product_catalog', COUNT(*) FROM supplier_product_catalog
UNION ALL SELECT 'orders', COUNT(*) FROM orders
UNION ALL SELECT 'order_items', COUNT(*) FROM order_items
UNION ALL SELECT 'payments', COUNT(*) FROM payments
UNION ALL SELECT 'reviews', COUNT(*) FROM reviews
UNION ALL SELECT 'order_deliveries', COUNT(*) FROM order_deliveries
ORDER BY count DESC;
```

### Storage Size by Table

```sql
SELECT 
  TABLE_NAME,
  ROUND(((data_length + index_length) / 1024 / 1024), 2) AS size_mb,
  TABLE_ROWS as rows
FROM information_schema.TABLES
WHERE TABLE_SCHEMA = 'businesslink'
ORDER BY data_length DESC;
```

### Data Quality Summary

```sql
SELECT 
  table_name,
  COUNT(*) as total_flags,
  COUNT(DISTINCT rule) as unique_rules,
  COUNT(DISTINCT record_key) as affected_records
FROM etl_dq_flags
WHERE run_id = (SELECT MAX(run_id) FROM etl_load_log)
GROUP BY table_name
ORDER BY total_flags DESC;
```

---

**Last Updated:** 2026-12-13 | **Version:** 1.0  
For questions or updates to this data dictionary, contact the data engineering team.
