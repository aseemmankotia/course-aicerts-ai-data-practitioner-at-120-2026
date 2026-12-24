## Chapter 3: Where Data Comes From and What Shape It Takes — Flashcards

| # | Front (Question) | Back (Answer) |
|---|-----------------|---------------|
| 1 | CSV vs JSON vs Parquet — which is columnar and best for large analytical queries? | Parquet. Columnar storage enables selective column reads and efficient compression. Exam tip: CSV for small flat exports, JSON for nested/semi-structured API data, Parquet for large-scale analytics. |
| 2 | Give one example each of structured, semi-structured, and unstructured data. | Structured: SQL table row. Semi-structured: JSON/XML document. Unstructured: image, video, audio file. Exam tip: semi-structured has partial organization (keys/tags) but no fixed schema. |
| 3 | Which HTTP method is used to retrieve data in a REST API without side effects? | GET. It is safe (read-only) and idempotent. Exam tip: GET never modifies server state. |
| 4 | HTTP status 429 during API data collection — meaning and action? | Too Many Requests (rate limit exceeded). Exam tip: implement exponential backoff and retry. |
| 5 | Differentiate HTTP status codes 401 vs 403 vs 404. | 401 = Unauthorized (missing/invalid credentials); 403 = Forbidden (valid credentials, no permission); 404 = Not Found. Exam tip: 401 vs 403 is a common point of confusion. |
| 6 | Core difference between batch and streaming data processing? | Batch processes data in fixed chunks/intervals (e.g., nightly ETL). Streaming processes data continuously as it arrives, near real-time. Exam tip: match latency requirement in the scenario to the correct processing type. |
| 7 | When should you choose a NoSQL store over a relational database? | When schema is flexible/variable, data is nested/hierarchical, and horizontal scalability is required. Choose relational when schema is fixed, ACID transactions and complex joins are needed. |
| 8 | Key limitation of CSV the exam tests? | No native support for nested/hierarchical data and no enforced schema or data types — values are plain text. Exam tip: use CSV only for flat tabular data. |
| 9 | Key characteristic of JSON the exam tests? | Supports nested objects/arrays (semi-structured), human-readable, default format for REST API payloads. |
| 10 | What does REST stand for, and what key constraint is most tested? | Representational State Transfer. Exam tip: statelessness — each request must contain all needed info; server stores no client session state. |
| 11 | Key ethical consideration when sourcing data via APIs or web scraping? | Check terms of service, data licensing, and consent; respect rate limits and robots.txt. Exam tip: unauthorized scraping of personal data can violate privacy laws (e.g., GDPR). |
| 12 | Give a streaming data example vs a batch data example. | Streaming: live IoT sensor feed, stock ticker. Batch: nightly database dump, monthly payroll file. Exam tip: scenario latency requirement determines the correct answer. |
