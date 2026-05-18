# Implementation Plan: Mastering Parameterized Queries

## Overview

This plan focuses on deep-diving into **parameterized queries** using Go and TimescaleDB. You will learn how to safely and efficiently query time-series data while protecting against SQL injection and handling complex data types.

## 1. Formatted Steps

### Phase 1: Basic Parameterized Filtering

- [ ] **Endpoint: `GET /metrics/search`**:
  - Implement a handler that accepts a `location` query parameter.
  - Use `$1` syntax in `pgx` to filter results: `SELECT * FROM weather_metrics WHERE location = $1`.
- [ ] **Data Mapping**: Ensure the Go `WeatherMetric` struct correctly captures the results via `rows.Scan`.

### Phase 2: Time-Range & Numeric Comparisons

- [ ] **Endpoint: `GET /metrics/range`**:
  - Accept `start`, `end` (timestamps), and `min_temp` (float) as query parameters.
  - Practice mapping string inputs to `time.Time` and `float64`.
  - Implement a query using multiple parameters: `WHERE time >= $1 AND time <= $2 AND temperature > $3`.

### Phase 3: Handling Sets & Arrays (The `IN` Clause)

- [ ] **Endpoint: `GET /metrics/multi-location`**:
  - Accept a comma-separated list of locations (e.g., `?locations=London,Paris`).
  - Learn how `pgx` handles Go slices as PostgreSQL arrays using the `ANY($1)` syntax, which is often more efficient and easier than building a dynamic `IN (?, ?, ?)` string.

### Phase 4: Optional Parameters & Dynamic Queries

- [ ] **Flexible Search**:
  - Create a handler where all filters (location, time, temp) are optional.
  - Practice building a query string dynamically _while still using parameters_ (e.g., appending `AND location = $n` and tracking the argument count).

### Phase 5: The "Security Lab" (SQL Injection)

- [ ] **Vulnerability Demo**: Create a (temporary) intentionally broken endpoint that uses `fmt.Sprintf` to build a query.
- [ ] **Exploitation**: Use `curl` to perform a basic SQL injection (e.g., passing `London' OR '1'='1`) to see how it bypasses logic.
- [ ] **The Fix**: Refactor the endpoint to use proper parameterization and verify the injection no longer works.

---

## 2. Key Learning Points

### Golang

- **Query Parameter Parsing**: Using `r.URL.Query()` to extract and validate user input.
- **Type Conversion**: Safely converting strings to `time.Time`, `int`, and `float64` with proper error handling.
- **Slices to SQL**: Passing Go slices to `pgx` and understanding the mapping to Postgres arrays.

### TimescaleDB / SQL

- **Positional Parameters**: Mastering the `$1, $2...` syntax.
- **Array Operators**: Using `ANY($1)` as a powerful alternative to the `IN` clause.
- **Security**: Understanding the mechanism of how parameterized queries separate code from data to prevent SQL injection.

## 3. Key Takeaways

- Never use `fmt.Sprintf` or string concatenation to build SQL queries with user input.
- Parameterized queries allow the database to cache execution plans, improving performance.
- `pgx` makes handling complex types like timestamps and arrays seamless when using parameters.
