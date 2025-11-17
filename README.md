# Shopify FMS System Architecture & Filter Documentation

## Table of Contents
1. [System Overview](#system-overview)
2. [Architecture Diagram](#architecture-diagram)
3. [Filter Types](#filter-types)
4. [Real-Time Filters (Shopify Search)](#real-time-filters-shopify-search)
5. [Historical Filters (Parquet)](#historical-filters-parquet)
6. [Filter Operators](#filter-operators)
7. [Task Execution System](#task-execution-system)
8. [Data Flow](#data-flow)
9. [Entity-Specific Filter Details](#entity-specific-filter-details)

---

## System Overview

The **Shopify FMS (Filter Management System)** is a backend service that provides powerful filtering capabilities for Shopify data. It supports two main types of filters:

1. **Real-Time Filters**: Query live Shopify data via GraphQL API
2. **Historical Filters**: Query historical data stored in Parquet files on S3

The system uses a **React Query Builder (RQB)** compatible JSONLogic format for filter definitions, allowing complex nested queries with AND/OR combinators.

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         Frontend Application                     │
│                    (React Query Builder UI)                      │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             │ HTTP/REST API
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                    FastAPI Backend (routes.py)                   │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Real-Time Filter Endpoints                              │  │
│  │  - GET  /filters/real-time                               │  │
│  │  - POST /filters/real-time/preview                       │  │
│  │  - GET  /filters/real-time/{entity}/options              │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Historical Filter Endpoints                             │  │
│  │  - GET  /filters/historical                               │  │
│  │  - POST /filters/historical/preview                       │  │
│  │  - GET  /filters/historical/{entity}/options             │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Task Management Endpoints                                │  │
│  │  - GET  /filters/tasks                                    │  │
│  │  - POST /filters/tasks/{task_id}/run                     │  │
│  └──────────────────────────────────────────────────────────┘  │
└────────────────────────────┬────────────────────────────────────┘
                             │
        ┌────────────────────┴────────────────────┐
        │                                         │
        ▼                                         ▼
┌──────────────────┐                    ┌──────────────────┐
│  Real-Time Path  │                    │ Historical Path  │
│                  │                    │                  │
│  ShopifySearch   │                    │ ParquetSearch    │
│  Filter          │                    │ Filter           │
│                  │                    │                  │
│  Converts        │                    │ Converts         │
│  JSONLogic →     │                    │ JSONLogic →      │
│  GraphQL Query   │                    │ Polars Expr      │
│                  │                    │                  │
│  Executes via    │                    │ Executes via     │
│  ShopifyClient   │                    │ Polars (S3)      │
│                  │                    │                  │
└────────┬─────────┘                    └────────┬─────────┘
         │                                       │
         ▼                                       ▼
┌──────────────────┐                    ┌──────────────────┐
│  Shopify GraphQL │                    │  S3 Parquet      │
│  API             │                    │  Files           │
│                  │                    │                  │
│  - Products      │                    │  - products.     │
│  - Variants      │                    │    parquet       │
│  - Collections   │                    │  - orders.       │
│  - Locations     │                    │    parquet       │
│                  │                    │  - ga.parquet    │
│                  │                    │  - ...           │
└──────────────────┘                    └──────────────────┘
         │                                       │
         └───────────────────┬───────────────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │  Filter Results  │
                    │  (JSON Response) │
                    └──────────────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │  Task System     │
                    │  (Optional)      │
                    │                  │
                    │  - Schedule      │
                    │  - Execute       │
                    │  - SNS Notify    │
                    └──────────────────┘
```

---

## Filter Types

### Real-Time Filters (QueryFilter)
- **Data Source**: Live Shopify GraphQL API
- **Storage**: DynamoDB (`shopify-search-filters` table)
- **Use Case**: Query current, up-to-date Shopify data
- **Entities**: Products, Variants, Collections, Locations
- **Execution**: Direct GraphQL queries to Shopify

### Historical Filters (ParquetFilter)
- **Data Source**: Parquet files stored in S3
- **Storage**: DynamoDB (`shopify-parquet-filters` table)
- **Use Case**: Query historical data with aggregations and joins
- **Entities**: Products, Orders, Collections, Product Variants, Locations, Publications, Inventory Levels, GA (Google Analytics)
- **Execution**: Polars-based queries on Parquet files
- **Features**: 
  - Dataset joins across multiple entities
  - Time-series filtering
  - Aggregations (sum, count, etc.)

---

## Real-Time Filters (Shopify Search)

### How Real-Time Filters Work

1. **Filter Definition**: User creates a filter using JSONLogic format
   ```json
   {
     "combinator": "and",
     "rules": [
       {"field": "title", "operator": "contains", "value": "snowboard"},
       {"field": "status", "operator": "=", "value": "ACTIVE"}
     ]
   }
   ```

2. **Conversion to Shopify Query**: The `ShopifySearchFilter.to_query()` method converts JSONLogic to Shopify search syntax:
   ```
   title:*snowboard* AND status:ACTIVE
   ```

3. **GraphQL Execution**: 
   - Builds a GraphQL query with the search string
   - Executes via `ShopifyClient`
   - Handles pagination automatically
   - Returns results as JSON

4. **Field Metadata**: Each entity has predefined fields with:
   - Available operators
   - Input types (text, number, datetime, etc.)
   - Value options (for dropdowns)
   - Descriptions

### Real-Time Filter Entities

#### 1. Products (`ShopifyProductSearchFields`)
**Available Fields** (sample):
- `id`: Product ID (numeric operators)
- `title`: Product title (string operators)
- `status`: ACTIVE, ARCHIVED, DRAFT (equality operators)
- `product_type`: Product type (string operators)
- `vendor`: Vendor name (string operators)
- `price`: Variant price (numeric operators)
- `inventory_total`: Total inventory (numeric operators)
- `tag`: Filter by tags (string operators)
- `created_at`, `updated_at`, `published_at`: Date/time fields

**Operators Supported**:
- Equality: `=`, `!=`
- Numeric: `=`, `!=`, `<`, `<=`, `>`, `>=`
- String: `=`, `!=`, `contains`, `beginsWith`, `endsWith`
- Boolean: `=`
- Time: `<`, `<=`, `>`, `>=`, `between`, `notBetween`

#### 2. Variants (`ShopifyProductVariantSearchFields`)
**Key Fields**:
- `barcode`, `sku`, `title`
- `delivery_profile_id`
- `taxable` (boolean)
- `tag`, `tag_not`

#### 3. Collections (`ShopifyCollectionSearchFields`)
**Key Fields**:
- `collection_type`: custom, smart
- `handle`, `title`
- `product_id`: Filter collections containing a product
- `published_status`, `publishable_status`

#### 4. Locations (`ShopifyLocationSearchFields`)
**Key Fields**:
- `active` (boolean)
- `name`, `address1`, `address2`, `city`, `country`, `province`, `zip`
- `geolocated` (boolean)
- `latitude`, `longitude` (numeric)

### Real-Time Filter Operator Mapping

| JSONLogic Operator | Shopify Syntax | Example |
|-------------------|----------------|---------|
| `=` | `:` | `status:ACTIVE` |
| `!=` | `:!=` | `status:!=DRAFT` |
| `>` | `:>` | `price:>100` |
| `>=` | `:>=` | `price:>=50` |
| `<` | `:<` | `price:<200` |
| `<=` | `:<=` | `price:<=150` |
| `contains` | `:*value*` | `title:*snowboard*` |
| `beginsWith` | `:value*` | `title:snowboard*` |
| `endsWith` | `:*value` | `title:*board` |
| `isNull` | `:*` | `tag:*` |
| `isNotNull` | `-field:*` | `-tag:*` |

**Special Handling**:
- String values with spaces are wrapped in quotes
- Wildcards are automatically added for `contains`, `beginsWith`, `endsWith`
- Boolean values are converted to lowercase strings

---

## Historical Filters (Parquet)

### How Historical Filters Work

1. **Filter Definition**: Similar JSONLogic format as real-time filters
   ```json
   {
     "combinator": "and",
     "rules": [
       {"field": "products.title", "operator": "contains", "value": "snowboard"},
       {"field": "orders.revenue", "operator": ">", "value": 1000}
     ]
   }
   ```

2. **Schema Resolution**: 
   - Identifies which entities are referenced (from field names like `products.title`, `orders.revenue`)
   - Resolves join dependencies recursively
   - Loads schemas for each entity

3. **Dataset Joins**:
   - Loads base entity Parquet file from S3
   - Joins related entities based on `_joins` configuration
   - Applies time-series filtering if specified
   - Performs aggregations before joining (for performance)

4. **Filter Conversion**: 
   - Converts JSONLogic to Polars expressions
   - Handles field metadata (data types, array columns, etc.)
   - Applies appropriate Polars methods based on operators

5. **Execution**:
   - Filters the joined dataframe
   - Removes duplicates on base entity ID
   - Selects requested columns
   - Returns results

### Historical Filter Entities

#### 1. Products (`ParquetProductSearchFields`)
**Base Entity**: `products`

**Available Joins**:
- **Orders**: Join on `products.id = orders.product_id`
  - Aggregations: `products_sold`, `revenue`, `net_revenue`
  - Time-series: Filtered by `order_created_at`
- **GA (Google Analytics)**: Join on `products.id = ga.product_id`
  - Aggregations: `views`, `add_to_carts`, `checkouts`, `revenue`
  - Time-series: Filtered by `ga.time`
- **Product Variants**: Join on `products.id = productVariants.product_id`
- **Inventory Levels**: Join via variants → inventory items
- **Locations**: Join via inventory levels

**Key Fields**:
- `id`, `title`, `handle`, `product_type`, `tags`, `status`, `vendor`
- `variant_number`: Number of variants
- `inventory_total`: Total inventory across all variants
- `publications`: Publication IDs (multiselect)
- Joined fields: `orders.products_sold`, `orders.revenue`, `ga.views`, etc.

#### 2. Product Variants (`ParquetProductVariantSearchFields`)
**Base Entity**: `productVariants`

**Available Joins**:
- **Products**: Join on `productVariants.product_id = products.id`

**Key Fields**:
- `id`, `title`, `sku`, `price`

**ParquetProductVariantSearchFields Execution Flowchart**:

```
┌─────────────────────────────────────────────────────────────────┐
│ 1. Filter Request Received                                      │
│    - Entity: productVariants                                    │
│    - Filter: JSONLogic format                                   │
│    - Columns: Requested output fields                            │
│    - Store: Store identifier                                     │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ 2. Parse Filter & Identify Required Entities                    │
│    - Extract field names from JSONLogic filter                  │
│    - Identify referenced entities:                              │
│      • productVariants.* (base entity)                          │
│      • products.* (if referenced in filter/columns)              │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ 3. Resolve Join Dependencies                                    │
│    - Check if products entity is needed                         │
│    - If products.* fields referenced:                           │
│      → Add products to required entities                        │
│    - Final entities: {productVariants, products}                │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ 4. Load Base Entity (productVariants)                           │
│    - S3 Path: s3://{bucket}/productVariants.{store}.parquet     │
│    - Load schema: polars_schemas.get_schema(PRODUCT_VARIANTS)    │
│    - Scan Parquet: pl.scan_parquet(path, schema=schema)         │
│    - Prefix columns: "productVariants.id",                      │
│                     "productVariants.title",                    │
│                     "productVariants.sku",                       │
│                     "productVariants.price", etc.               │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ 5. Join Products (if needed)                                   │
│    ┌────────────────────────────────────────────────────────┐  │
│    │ Join Configuration:                                    │  │
│    │ - left_on: "productVariants.product_id"              │  │
│    │ - right_on: "products.id"                             │  │
│    │ - how: "left"                                          │  │
│    │ - table: ParquetEntity.PRODUCTS                        │  │
│    └────────────────────────────────────────────────────────┘  │
│    │                                                           │
│    ├─→ Load products.parquet from S3                         │
│    ├─→ Apply schema validation                                │
│    ├─→ Prefix all columns: "products.*"                      │
│    ├─→ Perform LEFT JOIN                                      │
│    └─→ Result: Combined dataframe with both entities          │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ 6. Convert JSONLogic to Polars Expression                       │
│    ┌────────────────────────────────────────────────────────┐  │
│    │ Example Filter:                                        │  │
│    │ {                                                      │  │
│    │   "combinator": "and",                                │  │
│    │   "rules": [                                           │  │
│    │     {"field": "productVariants.price",                │  │
│    │      "operator": ">", "value": 50},                   │  │
│    │     {"field": "products.title",                       │  │
│    │      "operator": "contains", "value": "snowboard"}    │  │
│    │   ]                                                    │  │
│    │ }                                                      │  │
│    └────────────────────────────────────────────────────────┘  │
│    │                                                           │
│    ├─→ Parse JSONLogic recursively                            │
│    ├─→ Convert each rule to Polars expression:                │
│    │   • productVariants.price > 50                          │
│    │   • products.title.str.contains("snowboard")             │
│    ├─→ Combine with AND/OR logic                              │
│    └─→ Final expression: (price > 50) & (title contains ...) │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ 7. Apply Filter Expression                                      │
│    - df = df.filter(polars_expression)                         │
│    - Filter rows matching all conditions                       │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ 8. Deduplicate Results                                          │
│    - df = df.unique(subset=["productVariants.id"])             │
│    - Ensure one row per variant                                │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ 9. Apply Limit (if specified)                                  │
│    - df = df.limit(limit)  # Optional                          │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ 10. Select Requested Columns                                   │
│     - Ensure columns are prefixed correctly                    │
│     - df = df.select(columns)                                 │
│     - Example: ["productVariants.id",                          │
│                 "productVariants.title",                        │
│                 "productVariants.price",                        │
│                 "products.title"]                               │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ 11. Optimize Query Plan                                         │
│     - plan = df.explain(optimized=True)                        │
│     - Polars optimizes:                                        │
│       • Predicate pushdown                                     │
│       • Projection pushdown                                    │
│       • Join reordering                                        │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ 12. Execute Query & Collect Results                            │
│     - data = df.collect()                                      │
│     - Convert to dictionaries: data.to_dicts()                 │
│     - Result format:                                           │
│       [                                                        │
│         {                                                      │
│           "productVariants.id": "123",                         │
│           "productVariants.title": "Large / Red",              │
│           "productVariants.price": 99.99,                      │
│           "products.title": "Snowboard Pro"                    │
│         },                                                     │
│         ...                                                    │
│       ]                                                        │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ 13. Return Result Object                                       │
│     - Result(                                                  │
│         query=str(polars_expression),                         │
│         result=data,                                           │
│         duration=execution_time,                               │
│         count=len(data),                                       │
│         plan=optimized_plan                                     │
│       )                                                        │
└─────────────────────────────────────────────────────────────────┘
```

**Example Filter Scenarios**:

**Scenario 1: Filter Variants by Price and Product Title**
```json
{
  "entity": "productVariants",
  "filter": {
    "combinator": "and",
    "rules": [
      {"field": "productVariants.price", "operator": ">", "value": 50},
      {"field": "products.title", "operator": "contains", "value": "snowboard"}
    ]
  },
  "columns": ["productVariants.id", "productVariants.title", 
              "productVariants.price", "products.title"]
}
```

**Flow**:
1. Load `productVariants.parquet` (base)
2. Join `products.parquet` (because `products.title` is referenced)
3. Apply filter: `(price > 50) & (products.title contains "snowboard")`
4. Return matching variants with product information

**Scenario 2: Filter Variants by SKU Only**
```json
{
  "entity": "productVariants",
  "filter": {
    "field": "productVariants.sku",
    "operator": "=",
    "value": "SKU-12345"
  },
  "columns": ["productVariants.id", "productVariants.sku", "productVariants.price"]
}
```

**Flow**:
1. Load `productVariants.parquet` (base)
2. No join needed (only variant fields referenced)
3. Apply filter: `sku = "SKU-12345"`
4. Return matching variant

**Key Characteristics**:
- **Base Entity**: Always starts with `productVariants`
- **Simple Join Structure**: Only joins to `products` when needed
- **No Aggregations**: Unlike products entity, no aggregations are performed
- **No Time-Series**: No time-series filtering for variants
- **Field Access**: Can access both variant fields (`productVariants.*`) and product fields (`products.*`) when joined

#### 3. Collections (`ParquetCollectionSearchFields`)
**Base Entity**: `collections`

**Key Fields**:
- `id`, `title`, `handle`, `image`, `alt_text`
- `product_count`: Number of products
- `products`: Product IDs (array)
- `type`: custom, smart
- `sort_order`: MANUAL, BEST_SELLING, etc.
- `disjunctive`: boolean
- `updated_at`: datetime

#### 4. Orders (`ParquetOrderSearchFields`)
**Base Entity**: `orders`

**Key Fields**:
- `id`, `order_id`, `customer_id`, `product_id`, `variant_id`
- `order_created_at`, `order_updated_at`: datetime
- `quantity`, `price`, `price_discounted`, `net_price`: numeric
- `collection_ids`: array
- Aggregated fields: `products_sold`, `revenue`, `net_revenue`

#### 5. Locations (`ParquetLocationSearchFields`)
**Base Entity**: `locations`

**Key Fields**:
- `id`, `name`, `active` (boolean)
- `created_at`, `updated_at`: datetime

#### 6. Publications (`ParquetPublicationSearchFields`)
**Base Entity**: `publications`

**Key Fields**:
- `id`, `name`, `handle`

#### 7. Inventory Levels (`ParquetInventoryLevelSearchFields`)
**Base Entity**: `inventory_levels`

**Key Fields**:
- `id`, `location_id`, `inventory_item_id`
- `quantity`: numeric
- `updated_at`: datetime

#### 8. GA (Google Analytics) (`ParquetGASearchFields`)
**Base Entity**: `ga`

**Key Fields**:
- `time`: datetime (time-series)
- `item_id`, `item_name`
- `item_viewed`, `item_added_to_cart`, `item_checked_out`, `item_revenue`: numeric
- Aggregated fields: `views`, `add_to_carts`, `checkouts`, `revenue`

### Historical Filter Operator Mapping

| JSONLogic Operator | Polars Method | Notes |
|-------------------|---------------|-------|
| `=` | `eq()` | Equality |
| `!=` | `ne()` | Not equal |
| `>` | `gt()` | Greater than |
| `>=` | `ge()` | Greater or equal |
| `<` | `lt()` | Less than |
| `<=` | `le()` | Less or equal |
| `contains` | `str.contains()` or `list.contains()` | String or array |
| `doesNotContain` | `~str.contains()` or `~list.contains()` | Negated |
| `beginsWith` | `str.starts_with()` | String only |
| `endsWith` | `str.ends_with()` | String only |
| `in` | `is_in()` or `list.contains()` | Array-aware |
| `notIn` | `~is_in()` or `~list.contains()` | Negated |
| `isNull` | `is_null()` | Null check |
| `isNotNull` | `is_not_null()` | Not null |
| `between` | `is_between()` | Range |
| `notBetween` | `~is_between()` | Negated range |

**Special Handling**:
- **Array Columns**: For fields like `tags`, `products`, uses `list.contains()` instead of string operations
- **Datetime Columns**: Converts timezone-aware datetimes to naive for comparison
- **String Columns**: Converts to lowercase for case-insensitive matching (except `products.status`)
- **Multiselect Values**: Automatically splits comma-separated values into arrays
- **Numeric Parsing**: Automatically converts string numbers to float/int

### Join Configuration

Each entity defines its joins in the `_joins` attribute:

```python
_joins: list[DatasetJoin] = [
    DatasetJoin(
        left_on="products.id",
        right_on="orders.product_id",
        table=ParquetEntity.ORDERS,
        timeseries_column="orders.order_created_at",  # Optional
        aggregations=Aggregations(
            group_by="orders.product_id",
            columns={
                "orders.products_sold": pl.col("orders.quantity").sum(),
                "orders.revenue": pl.col("orders.price").sum(),
            }
        ),
        how="left"  # Join strategy
    )
]
```

**Join Process**:
1. Identifies required entities from filter fields and requested columns
2. Resolves dependencies recursively (if entity A needs B, and B needs C, all are loaded)
3. Loads Parquet files from S3 with schema validation
4. Applies time-series filtering if `timeseries_column` is specified
5. Performs aggregations if defined
6. Joins datasets in dependency order
7. Prefixes all columns with entity name (e.g., `products.id`, `orders.revenue`)

---

## Filter Operators

### Operator Categories

#### 1. Equality Operators (`EQUALITY_OPERATORS`)
- `=`: equals
- `!=`: not equals
- **Use Cases**: IDs, status fields, boolean fields

#### 2. Numeric Operators (`NUMERIC_OPERATORS`)
- `=`, `!=`, `<`, `<=`, `>`, `>=`
- **Use Cases**: Prices, quantities, counts, measurements

#### 3. String Operators (`STRING_OPERATORS`)
- `=`, `!=`, `contains`, `beginsWith`, `endsWith`
- **Use Cases**: Titles, descriptions, handles, tags

#### 4. Multi-Select Operators (`MULTI_SELECT_OPERATORS`)
- `in`, `notIn`, `contains`, `doesNotContain`
- **Use Cases**: Tags, product types, collections (array fields)

#### 5. Boolean Operators (`BOOLEAN_OPERATORS`)
- `=`
- **Use Cases**: Active/inactive flags, boolean fields

#### 6. Time Operators (`TIME_OPERATORS`)
- `<`, `<=`, `>`, `>=`, `between`, `notBetween`
- **Use Cases**: Created dates, updated dates, time-series data

#### 7. Null Operators (`NULL_OPERATORS`)
- `isNull`, `isNotNull`
- **Use Cases**: Optional fields, missing data checks

#### 8. Range Operators (`RANGE_OPERATORS`)
- `between`, `notBetween`
- **Use Cases**: Price ranges, date ranges, numeric ranges

### Operator Value Processing

**Real-Time Filters**:
- Strings with spaces → wrapped in quotes
- Boolean values → lowercase strings
- Wildcards added for `contains`, `beginsWith`, `endsWith`

**Historical Filters**:
- Datetime strings → parsed and converted to naive datetime
- Comma-separated values → split into arrays for multiselect
- String numbers → converted to float/int
- Array columns → values wrapped in arrays

---

## Task Execution System

### FilterTask Model

A `FilterTask` links a filter to scheduled execution and notifications:

```python
class FilterTask:
    id: str
    filter_id: str  # References QueryFilter or ParquetFilter
    store: str
    app: str
    filter_type: FilterType  # "search" or "parquet"
    status: TaskStatus  # ACTIVE, INACTIVE
    execution_status: TaskExecutionStatus  # IN_PROGRESS, COMPLETED, FAILED
    schedule_expression: str  # CloudWatch Events expression
    schedule_enabled: bool
    sns_topic: str  # Optional SNS topic for notifications
    logs: list[FilterTaskLog]  # Execution history
```

### Task Execution Flow

```
┌─────────────────────────────────────────────────────────────┐
│ 1. Task Created/Scheduled                                    │
│    - FilterTask saved to DynamoDB                            │
│    - schedule_enabled = true                                 │
└────────────────────┬──────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│ 2. CloudWatch Events Rule Created                            │
│    - Rule name: {app}_{store}_{task_id}                     │
│    - Schedule: rate(5 minutes) or cron(...)                 │
│    - Target: SNS Topic                                       │
└────────────────────┬──────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│ 3. CloudWatch Triggers SNS                                   │
│    - Sends message with task_id, store, app                  │
└────────────────────┬──────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│ 4. Lambda Handler Receives Event                            │
│    - Parses SNS message                                      │
│    - Loads FilterTask from DynamoDB                          │
└────────────────────┬──────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│ 5. Task Execution                                            │
│    - Loads associated filter (QueryFilter or ParquetFilter) │
│    - Determines filter class (ShopifySearchFilter or         │
│      ParquetSearchFilter)                                    │
│    - Executes filter.execute()                               │
│    - Extracts entity IDs from results                        │
└────────────────────┬──────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│ 6. Result Processing                                         │
│    - Updates execution_status                                │
│    - Logs execution (matched_entity_ids, duration)           │
│    - Saves to DynamoDB                                       │
└────────────────────┬──────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│ 7. Notification (if sns_topic set)                           │
│    - Sends SNS message with matched entity IDs               │
│    - Message format: {function: "filter_task_matched",      │
│      args: {task_id, store, app, filter_id, matches}}        │
└─────────────────────────────────────────────────────────────┘
```

### Schedule Expressions

**Rate Expressions**:
- `rate(5 minutes)`: Every 5 minutes
- `rate(1 hour)`: Every hour
- `rate(1 day)`: Every day

**Cron Expressions**:
- `cron(0 12 * * ? *)`: Daily at 12:00 PM UTC
- `cron(15 10 ? * MON-FRI *)`: Weekdays at 10:15 AM UTC
- `cron(0 9 ? * SUN *)`: Every Sunday at 9:00 AM UTC

### Manual Execution

Tasks can be executed manually via:
```
POST /filters/tasks/{task_id}/run
```

This bypasses the schedule and executes immediately.

---

## Data Flow

### Real-Time Filter Data Flow

```
User Input (JSONLogic)
    │
    ▼
ShopifySearchFilter.to_query()
    │
    ▼
Shopify GraphQL Query String
    │
    ▼
ShopifyClient.graphql()
    │
    ▼
Shopify API Response
    │
    ▼
Result Object (JSON)
    │
    ▼
Frontend/API Response
```

### Historical Filter Data Flow

```
User Input (JSONLogic)
    │
    ▼
ParquetSearchFilter.to_query()
    │
    ▼
Polars Expression
    │
    ▼
Load Base Entity Parquet (S3)
    │
    ▼
Identify Required Joins
    │
    ▼
Load & Join Related Entities
    │
    ├─ Apply Time-Series Filters
    ├─ Perform Aggregations
    └─ Join Datasets
    │
    ▼
Apply Filter Expression
    │
    ▼
Select Columns & Deduplicate
    │
    ▼
Collect Results
    │
    ▼
Result Object (JSON)
    │
    ▼
Frontend/API Response
```

---

## Entity-Specific Filter Details

### Products (Historical)

**Complex Join Example**:
```
products (base)
    │
    ├─→ orders (join on products.id = orders.product_id)
    │      └─ Aggregations: products_sold, revenue, net_revenue
    │      └─ Time-series: order_created_at
    │
    ├─→ ga (join on products.id = ga.product_id)
    │      └─ Aggregations: views, add_to_carts, checkouts, revenue
    │      └─ Time-series: ga.time
    │
    ├─→ productVariants (join on products.id = productVariants.product_id)
    │      │
    │      └─→ inventory_levels (join on variant.inventory_item_id)
    │             │
    │             └─→ locations (join on inventory_levels.location_id)
```

**Filter Example**:
```json
{
  "combinator": "and",
  "rules": [
    {"field": "products.title", "operator": "contains", "value": "snowboard"},
    {"field": "orders.revenue", "operator": ">", "value": 1000},
    {"field": "orders.order_created_at", "operator": "between", 
     "value": ["2024-01-01T00:00:00", "2024-12-31T23:59:59"]},
    {"field": "ga.views", "operator": ">", "value": 100}
  ]
}
```

This filter:
1. Loads `products.parquet`
2. Joins `orders.parquet` (filtered by date range, aggregated by product_id)
3. Joins `ga.parquet` (filtered by date range, aggregated by product_id)
4. Applies all filter conditions
5. Returns matching products with aggregated metrics

### Orders (Historical)

**Time-Series Filtering**:
Orders are time-series data. When filtering products by order metrics, you can specify:
- `timeseries_start`: Start date for order filtering
- `timeseries_end`: End date for order filtering

Only orders within this range are included in aggregations.

**Example**:
```json
{
  "entity": "products",
  "filter": {
    "field": "orders.revenue",
    "operator": ">",
    "value": 1000
  },
  "timeseries_start": "2024-01-01T00:00:00",
  "timeseries_end": "2024-12-31T23:59:59"
}
```

---

## Key Features

### 1. Dynamic Field Options
- For multiselect fields, the system scans Parquet files to populate dropdown values
- If unique values exceed `MAX_DROPDOWN_VALUES`, field switches to text input
- Values are cached per store

### 2. Field Prefixing
- All fields are prefixed with entity name (e.g., `products.id`, `orders.revenue`)
- Prevents naming conflicts in joins
- Makes it clear which entity a field belongs to

### 3. Recursive Join Resolution
- Automatically resolves join dependencies
- If filtering on `orders.revenue` requires joining orders, and orders join requires products, both are loaded
- Prevents missing data issues

### 4. Aggregation Before Join
- For performance, aggregations are performed before joining
- Reduces data size before expensive join operations
- Example: Sum all order quantities per product before joining to products

### 5. Time-Series Optimization
- Time-series columns are filtered early in the join process
- Reduces data volume before aggregations
- Only relevant time periods are processed

### 6. Lazy Evaluation
- Uses Polars LazyFrames for query optimization
- Query plan is optimized before execution
- Only collects results at the end

---

## API Endpoints Summary

### Real-Time Filters
- `GET /filters/real-time` - List all real-time filters
- `GET /filters/real-time/{filter_id}` - Get specific filter
- `PUT /filters/real-time` - Save/update filter
- `DELETE /filters/real-time/{filter_id}` - Delete filter
- `POST /filters/real-time/preview` - Preview filter results
- `GET /filters/real-time/{entity}/options` - Get available fields for entity

### Historical Filters
- `GET /filters/historical` - List all historical filters
- `GET /filters/historical/{filter_id}` - Get specific filter
- `PUT /filters/historical` - Save/update filter
- `DELETE /filters/historical/{filter_id}` - Delete filter
- `POST /filters/historical/preview` - Preview filter results
- `GET /filters/historical/{entity}/options` - Get available fields for entity

### Tasks
- `GET /filters/tasks` - List all tasks
- `GET /filters/tasks/{task_id}` - Get specific task
- `PUT /filters/tasks/{task_id}` - Save/update task (auto-schedules if enabled)
- `DELETE /filters/tasks/{task_id}` - Delete task (unschedules)
- `POST /filters/tasks/{task_id}/run` - Execute task immediately

---

## Best Practices

1. **Use Historical Filters for Analytics**: Historical filters support joins and aggregations, making them ideal for analytics queries

2. **Use Real-Time Filters for Current State**: Real-time filters are better for checking current product status, inventory, etc.

3. **Optimize Time-Series Queries**: Always specify `timeseries_start` and `timeseries_end` when filtering by time-series data to improve performance

4. **Limit Result Sets**: Use the `limit` parameter in preview endpoints to avoid large result sets during testing

5. **Combine Filters with Tasks**: Use tasks to schedule regular filter executions and get notifications when conditions are met

6. **Field Selection**: Only request columns you need to reduce data transfer and processing time

---

## Conclusion

The Shopify FMS system provides a powerful, flexible filtering system for both real-time and historical Shopify data. By using JSONLogic format, it supports complex nested queries while maintaining a user-friendly interface. The separation between real-time and historical filters allows users to choose the right tool for their specific use case.

