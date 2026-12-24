## Chapter 3: Where Data Comes From and What Shape It Takes — Practice Questions

**Q1.** A company ingests telemetry from 50,000 IoT sensors every second and must display updates on a dashboard within 2 seconds of generation. Which approach BEST meets this requirement?

A) Nightly batch ETL job that aggregates sensor data into a data warehouse
B) Streaming ingestion pipeline that processes events as they arrive
C) Manual CSV export uploaded hourly by an operator
D) One-time bulk migration of historical sensor logs

<details>
<summary>Answer</summary>

**Correct: B**

Streaming processes events continuously as they arrive, enabling sub-second to low-second latency required by the dashboard.

**Why the others are wrong:**
- Nightly batch introduces hours of delay, failing the 2-second requirement
- Manual hourly upload cannot meet near real-time latency and doesn't scale to 50,000 sensors/second
- One-time migration only moves historical data, not live updates

</details>

---

**Q2.** A retailer has 5 years of historical sales records with a fixed schema (date, store_id, amount) and runs large analytical aggregation queries over specific columns. Which file format gives the BEST read performance and compression for this workload?

A) CSV
B) Parquet
C) XML
D) Plain text log file

<details>
<summary>Answer</summary>

**Correct: B**

Parquet is columnar, allowing the query engine to read only needed columns and apply efficient compression — ideal for large analytical workloads.

**Why the others are wrong:**
- CSV is row-based with no compression or type metadata, slower for column-selective analytics at scale
- XML is verbose, row/tag-oriented, and inefficient for large-scale analytics
- Plain text logs have no structure or compression and aren't queryable efficiently

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q3.** A company receives webhook payloads from a third-party API containing deeply nested, variable JSON fields with no fixed schema, and needs to store them in a data lake while preserving their structure. Which data type/storage approach is MOST appropriate?

A) Force the data into a relational table with a strict fixed schema
B) Store as unstructured binary blobs with no parsing
C) Store as semi-structured data, preserving the JSON hierarchy
D) Flatten everything into a single CSV row per payload

<details>
<summary>Answer</summary>

**Correct: C**

Semi-structured storage (e.g., JSON documents) preserves nested keys/values without forcing a rigid schema, matching the variable structure of the payloads.

**Why the others are wrong:**
- A strict relational schema would break or require constant redesign when payload structure changes
- Unstructured binary storage discards the structure/queryability already present in the JSON keys
- Flattening into CSV loses nested relationships and variable fields

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q4.** A development team needs to store product documents where each product can have a different, flexible set of attributes (e.g., some have 'color', others have 'voltage'), and the system must scale horizontally across many servers. Which data store type should they choose?

A) Traditional relational database with normalized tables
B) Flat CSV files on a single server
C) Data warehouse with a star schema
D) NoSQL document store

<details>
<summary>Answer</summary>

**Correct: D**

NoSQL document stores support flexible, schema-less documents per record and are designed for horizontal scaling.

**Why the others are wrong:**
- Relational databases require a fixed schema, forcing nulls or migrations for varying attributes
- Flat CSV files have no schema flexibility for varying fields and don't scale horizontally
- A data warehouse star schema is optimized for analytics on fixed dimensions/facts, not flexible transactional documents

</details>

---

**Q5.** An application needs to periodically pull read-only data from a third-party REST API without modifying any resources on the server. Which HTTP method should be used?

A) POST
B) GET
C) PUT
D) DELETE

<details>
<summary>Answer</summary>

**Correct: B**

GET is the standard REST method for retrieving data; it is safe (no side effects) and idempotent.

**Why the others are wrong:**
- POST is used to create or submit new data, causing a state change
- PUT is used to update/replace an existing resource
- DELETE removes a resource — not appropriate for data retrieval

</details>

---

**Q6.** While collecting data from a REST API on a schedule, your requests begin returning HTTP 429 responses. What is the CORRECT response to this status code?

A) Implement exponential backoff and retry the request after waiting
B) Treat it as a server crash and stop all requests permanently
C) Immediately retry the same request in a tight loop with no delay
D) Ignore the response code and continue as if the request succeeded

<details>
<summary>Answer</summary>

**Correct: A**

HTTP 429 means 'Too Many Requests' (rate limit exceeded); the correct handling is backoff-and-retry to respect the API's rate limits.

**Why the others are wrong:**
- 429 is not a crash — it's a rate-limit signal, not a fatal server error
- Retrying immediately in a tight loop worsens the rate-limit violation and may get the client blocked
- Ignoring the code means losing data since the request did not actually succeed

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q7.** A data engineering team is exporting a 2TB analytical dataset with many repeated categorical values and needs to minimize storage cost while supporting fast column-level queries. Which file format configuration should they choose?

A) CSV with no compression
B) JSON with pretty-print formatting enabled
C) Parquet using columnar storage and compression
D) XML with full schema validation enabled

<details>
<summary>Answer</summary>

**Correct: C**

Parquet's columnar layout combined with compression (e.g., dictionary/run-length encoding on repeated categorical values) minimizes storage and speeds up column-selective queries.

**Why the others are wrong:**
- Uncompressed CSV has no columnar benefits and large storage footprint at this scale
- Pretty-printed JSON adds whitespace/size overhead and is row/document-oriented, not columnar
- XML with schema validation adds parsing overhead and verbosity without columnar query benefits

</details>

---

**Q8.** Which statement correctly differentiates structured data from semi-structured data?

A) Structured data has no fixed schema, while semi-structured data always conforms to relational tables
B) Semi-structured data cannot contain nested fields or hierarchies
C) Structured data fits a fixed schema with defined rows/columns (e.g., SQL tables); semi-structured data has a flexible schema using tags or key-value pairs (e.g., JSON, XML)
D) Structured data includes formats like images and video, while semi-structured data is only text

<details>
<summary>Answer</summary>

**Correct: C**

Structured data has a rigid, predefined schema (rows/columns); semi-structured data has some organizational markers (tags/keys) but no fixed schema.

**Why the others are wrong:**
- This reverses the definitions — structured data IS the one with a fixed schema
- Semi-structured formats like JSON and XML commonly contain nested/hierarchical fields
- Images and video are unstructured, not structured, data

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

