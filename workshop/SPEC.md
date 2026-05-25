# Reports API Specification

## Overview
A FastAPI service that exposes a paginated, filterable,
sortable /reports endpoint backed by 120 in-memory records.

## Endpoints

### GET /health
Returns: { "status": "ok" }

### GET /reports
Returns paginated list of reports.

## Data Model
- id: unique identifier (1-120)
- title: report title
- status: pending, approved, rejected, archived
- owner: report owner name
- amount: monetary amount (100 to 50000)
- created_at: UTC timestamp (2023-2024)

## Query Parameters
- status: filter by status
- date_from: filter from date (inclusive)
- date_to: filter to date (inclusive)
- sort: sort by field (default: created_at)
- descending: sort direction (default: true)
- offset: pagination offset (default: 0)
- limit: page size 1-200 (default: 20)

## Response Shape
{
  "total": 42,
  "offset": 0,
  "limit": 20,
  "items": [...]
}

## Dataset
- 120 rows, deterministic (fixed random seed)
- 30 records each of all 4 statuses
- Dates spread across 2023-2024