### Architecture

### 1. Architecture Style

* Microservices

* Event-driven

* Stateless APIs

* Database per service

* Asynchronous media processing

### 2. High-Level Diagram

Client (Web / Mobile)

Load Balancer

API Gateway

Auth

User

Video

Upload

Comment

Like

Subscription

Search

Notification

### Kafka

Event Bus

Encoding Worker

Thumbnail Worker

Analytics Worker

PostgreSQL

Redis

MinIO / S3

OpenSearch

### 3. Sync vs Async

| Synchronous (REST) | Asynchronous (Kafka) |
| ------------------ | -------------------- |
| Login              | Video Uploaded       |
| Get Video          | Video Encoded        |
| Create Comment     | Thumbnail Created    |
| Like Video         | Notification Send    |
| Subscribe          | Analytics Event      |

### 4. Upload Flow

Upload Service

MinIO

Kafka

Encoding Worker

Thumbnail Worker

Video Service

### Published

### 5. Watch Video Flow

Client

Gateway

Video Service

CDN / S3

Analytics

History

Recommend

### 6. Database Ownership

| Service      | Owns          |
| ------------ | ------------- |
| Auth         | users, tokens |
| User         | profiles      |
| Video        | videos        |
| Comment      | comments      |
| Like         | likes         |
| Playlist     | playlists     |
| History      | watch_history |
| Subscription | subscriptions |

Rule:

No shared tables between services.

### 7. Infrastructure

| Component  | Purpose            |
| ---------- | ------------------ |
| PostgreSQL | Transactional data |
| Redis      | Cache + rate limit |
| MinIO/S3   | Video storage      |
| Kafka      | Event bus          |
| OpenSearch | Search index       |
| Prometheus | Metrics            |
| Grafana    | Dashboards         |
| ELK        | Logs               |

### 8. Security

* JWT access token

* Refresh token

* Argon2 password hashing

* HTTPS only

* Redis rate limiting

* Role-based access control

* File type validation

* Maximum upload size validation

### 9. Observability

Every service exposes:

* GET /health

* GET /metrics

* Structured JSON logs

* Trace IDs

* Request IDs

### 10. Scaling Strategy

| Service             | Scale Trigger         |
| ------------------- | --------------------- |
| API Gateway         | Request volume        |
| Video Service       | Read traffic          |
| Upload Service      | Upload traffic        |
| Encoding Worker     | Queued videos         |
| Search Service      | Search QPS            |
| Analytics Worker    | Event throughput      |
| Notification Worker | Pending notifications |

### 11. Failure Handling

| Failure            | Action                  |
| ------------------ | ----------------------- |
| Encoding fails     | Retry → DLQ             |
| Thumbnail fails    | Retry                   |
| Notification fails | Retry later             |
| Search index fails | Re-index asynchronously |
| Analytics fails    | Reprocess from Kafka    |
| Redis fails        | Fallback to DB          |

### 12. Final Principles

* One service = one business capability

* One database per service

* Use events for cross-service communication

* Keep APIs stateless

* Store media in object storage, not PostgreSQL

* Cache hot data in Redis

* Search from OpenSearch, not PostgreSQL

* Isolate failures with retries and DLQs

Next file:

docs/04-service-boundaries.md — exact responsibilities of each microservice.

This architecture is sufficient to start implementation.
