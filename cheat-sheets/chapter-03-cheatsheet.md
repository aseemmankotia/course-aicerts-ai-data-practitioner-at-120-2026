## Chapter 3 Cheat Sheet — Data Sources and Types (6%)

### Data Type Spectrum
| Type | Schema | Example |
|---|---|---|
| Structured | Fixed (rows/columns) | SQL table |
| Semi-structured | Flexible (tags/keys) | JSON, XML |
| Unstructured | None | Image, video, audio |

### File Format Use Cases
| Format | Structure | Best For | Weakness |
|---|---|---|---|
| CSV | Flat rows | Small/simple tabular exports | No nesting, no types, no schema |
| JSON | Semi-structured, nested | API payloads, variable schema | Verbose, row-oriented |
| Parquet | Columnar | Large-scale analytics, compression | Not human-readable |

**Rule of thumb:** CSV = simple flat data. JSON = nested/variable API data. Parquet = large analytical datasets needing compression + fast column reads.

### Batch vs Streaming
| Aspect | Batch | Streaming |
|---|---|---|
| Latency | Minutes–hours (scheduled) | Seconds or less (continuous) |
| Use case | Nightly ETL, monthly reports | IoT telemetry, live dashboards |
| Data volume handling | Large fixed chunks | Continuous event flow |

### Relational vs NoSQL
| Aspect | Relational (SQL) | NoSQL |
|---|---|---|
| Schema | Fixed, enforced | Flexible/schema-less |
| Scaling | Vertical (primarily) | Horizontal |
| Best for | ACID transactions, joins | Variable/nested documents, high scale |

### REST/API Basics
| HTTP Method | Purpose |
|---|---|
| GET | Retrieve data (safe, idempotent) |
| POST | Create new resource |
| PUT | Update/replace resource |
| DELETE | Remove resource |

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 401 | Unauthorized (bad/missing credentials) |
| 403 | Forbidden (valid credentials, no permission) |
| 404 | Not Found |
| 429 | Too Many Requests — rate limited, use backoff |
| 500 | Server Error |

**REST key trait:** Statelessness — each request is self-contained; no client session stored server-side.

### Data Sourcing Ethics
- Verify terms of service / API license before collection
- Respect rate limits and `robots.txt`
- Avoid collecting personal data without consent (privacy regulations, e.g., GDPR)

### Common Exam Traps
1. Choosing CSV for nested/variable data (no native nesting support)
2. Confusing 401 (auth) vs 403 (permission)
3. Picking batch processing for a near real-time latency requirement
4. Mislabeling JSON/XML as "unstructured" instead of semi-structured
5. Retrying immediately on HTTP 429 instead of backing off
