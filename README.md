# Shoprenter to BigQuery Product Sync using n8n

A production-style automation workflow built with **n8n** to synchronize product data from **Shoprenter** into **Google BigQuery**.

This project was created for a client who needed a reliable way to move a large Shoprenter product catalog into BigQuery for reporting, analytics, and business operations.

The solution handles product extraction, metadata enrichment, data transformation, staging, soft-delete reconciliation, and MERGE / UPSERT logic inside BigQuery.

---

## Project Overview

The client had a large Shoprenter product catalog and needed product data available in BigQuery.

A simple API-to-database connection was not enough because the system had to handle:

- Large product volume
- Shoprenter API pagination
- Product names and descriptions from secondary API routes
- Manufacturer metadata
- Nested API responses
- BigQuery schema mapping
- Duplicate prevention
- Product updates
- Soft-deleted products
- Repeatable sync runs

The final solution uses n8n as the automation layer and BigQuery as the data warehouse.

---

## Business Problem

The client was facing issues with product data consistency and reporting.

Their main challenges were:

- Product data was not reliably available in BigQuery
- Manual checks were required to validate product records
- Duplicate product rows could appear during repeated imports
- Product updates needed to overwrite old data safely
- Deleted products needed to remain available for historical reporting
- Product names, descriptions, and metadata required additional API calls
- The system needed to scale for a large ecommerce catalog

The business needed a dependable product data pipeline that could support cleaner reporting and better decision-making.

---

## Key Features

- Shoprenter product extraction
- Pagination support
- Product metadata enrichment
- Product name extraction
- Short and long description extraction
- Manufacturer metadata handling
- BigQuery staging-table architecture
- BigQuery MERGE / UPSERT logic
- Duplicate prevention using `sr_product_id`
- Soft-delete handling using `is_active`
- Transformation using n8n Code nodes
- Schema normalization for BigQuery
- Retry-friendly workflow structure
- Scalable architecture for future improvements

## Tech Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Shoprenter API | Product data source |
| Google BigQuery | Data warehouse |
| JavaScript Code Nodes | Data transformation |
| BigQuery SQL | MERGE / UPSERT and reconciliation logic |
| HTTP Basic Auth | Shoprenter API authentication |

## Business Impact

This automation helped the client create a reliable product data foundation.

Instead of spending time checking exports, fixing duplicates, and manually validating product information, the client now has an automated pipeline that keeps product data structured and ready inside BigQuery.

The result is:

- Faster reporting
- Cleaner product analytics
- Less manual data cleanup
- Fewer duplicate records
- Better visibility into product status
- A scalable foundation for future ecommerce data operations

This allows the client team to focus more on operations, sales, and growth instead of manual data handling.

---

## Solution Summary

The solution was built as an ETL pipeline:

```text
Shoprenter API
      ↓
n8n Main Sync Workflow
      ↓
Product Enrichment Workflow
      ↓
Data Transformation Pipeline
      ↓
BigQuery Staging Table
      ↓
Soft Delete Reconciliation
      ↓
MERGE / UPSERT
      ↓
BigQuery Production Table



Soft-delete handling using is_active
Transformation using n8n Code nodes
Schema normalization for BigQuery
Retry-friendly workflow structure
Scalable architecture for future improvements
