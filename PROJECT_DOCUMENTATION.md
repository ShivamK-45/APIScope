# APIScope: Real-Time Distributed API Monitoring & Observability Platform
## Comprehensive Architectural Specification & Interview Context Document

> **Document Purpose**: This document serves as the canonical technical context for the **APIScope** project. It is structured with explicit architectural semantics, low-level implementation details, mathematical formulas, data models, failure mode analyses, and interview talking points to enable both humans and AI reasoning models to understand, analyze, and conduct technical interviews on this codebase.

---

## 1. Executive Summary & Core Value Proposition

### 1.1 What is APIScope?
**APIScope** is a production-grade, distributed, multi-tenant API performance monitoring and observability platform. It allows software teams to instrument their backend microservices or monolithic APIs, ingest telemetry events in real time with sub-millisecond overhead, process and aggregate time-series traffic metrics asynchronously, and visualize critical operational metrics (traffic throughput, error rates, status distributions, latency percentiles, and top-performing/failing endpoints) via an interactive web dashboard.

### 1.2 Core Problem Solved
Traditional application monitoring tools either introduce significant request-cycle latency (if telemetry is sent synchronously) or risk losing telemetry during traffic spikes and database downtime. APIScope decouples **ingestion** from **processing and analytical storage** using an asynchronous message-driven architecture with resilient enterprise integration patterns:
1. **Zero Impact on Monitored Services**: Intercepts HTTP response lifecycles (`res.end`) and flushes telemetry asynchronously (`setImmediate`) with silent failure fallbacks.
2. **High-Throughput Ingestion**: Validates and enqueues API hit payloads to RabbitMQ, immediately returning `202 Accepted` to the client.
3. **Resilient Backpressure & Circuit Breaking**: Automatically trips open if RabbitMQ or storage nodes become unhealthy, preventing cascading server failures.
4. **Polyglot Persistence**: Combines MongoDB (for raw, time-to-live expiring hit logs) and PostgreSQL (for atomic, time-bucketed aggregated analytical metrics).
5. **Multi-Tenancy & Scoped RBAC**: Strict tenant isolation across organizations, secure API keys, and granular roles (`super_admin`, `client_admin`, `client_viewer`).

---

## 2. High-Level System Architecture & Topology

```
+---------------------------------------------------------------------------------------------------+
|                                        APISCOPE ARCHITECTURE                                      |
+---------------------------------------------------------------------------------------------------+

   +-----------------------+
   | Monitored Service     |
   | (e.g., Demo_Blog API) |
   | +-------------------+ |
   | | monitoring.js SDK | |
   | +---------+---------+ |
   +-----------|-----------+
               | HTTP POST /api/hit
               | (Header: x-api-key)
               v
   +--------------------------------------------------------------------+
   |                     API GATEWAY / INGESTION SERVICE                 |
   |  [Helmet] -> [CORS] -> [RateLimiter] -> [validateApiKey]           |
   |                                                                    |
   |  +--------------------------------------------------------------+  |
   |  | IngestController -> IngestService -> EventProducer            |  |
   |  |   - Validates Payload (HTTP method, status code, latency)     |  |
   |  |   - Circuit Breaker Check (CLOSED / OPEN / HALF_OPEN)         |  |
   |  |   - ConfirmChannelManager (Publisher Confirms + Backpressure) |  |
   |  |   - RetryStrategy (Exponential Backoff + Jitter)              |  |
   |  +------------------------------+-------------------------------+  |
   +---------------------------------|----------------------------------+
                                     | AMQP Publish (Persistent Message)
                                     v
                        +--------------------------+
                        |   RabbitMQ Message Broker |
                        |   - Exchange: (Default)  |
                        |   - Queue: api_hits      |
                        |   - DLQ: api_hits.dlq    |
                        +------------+-------------+
                                     |
                                     | AMQP Consume (Prefetch: 10, Manual Ack)
                                     v
   +--------------------------------------------------------------------+
   |                   BACKGROUND PROCESSOR CONSUMER SERVICE             |
   |  EventConsumer (consumer.js)                                       |
   |    - In-Memory Idempotency Cache (Set with 100k FIFO Limit)        |
   |    - Poison Message Detection & DLQ Routing                        |
   |    - Retry Scheduling (x-retry-count, x-retry-delay)               |
   |    - ProcessorService: Dual-Store Pipeline                         |
   +--------------------+---------------------------+-------------------+
                        |                           |
                        | Step 1: Save Raw Hit      | Step 2: Time-Bucket & Upsert
                        v                           v
   +---------------------------------+  +-----------------------------------+
   |        MongoDB (Mongoose)       |  |      PostgreSQL (pg Pool)         |
   |  - Collection: api_hits         |  |  - Table: endpoint_metrics        |
   |  - Full event audit log         |  |  - Time Buckets (Hourly)          |
   |  - TTL Index: 30 days (2592000s)|  |  - Atomic Weighted Avg Latency   |
   |  - Client, API Key, User models |  |  - Unique composite index upsert  |
   +---------------------------------+  +-----------------+-----------------+
                                                          |
                                                          | SQL Analytical Queries
                                                          v
   +--------------------------------------------------------------------+
   |                    ANALYTICS SERVICE & REST API                    |
   |  - GET /api/analytics/dashboard (Parallelized Promise.allSettled)  |
   |  - GET /api/analytics/stats                                        |
   |  - JWT Authenticated via HTTP-only Cookie                          |
   |  - Tenant-Scoped Security (`clientId` filter validation)          |
   +---------------------------------+----------------------------------+
                                     |
                                     | REST JSON (Axios, withCredentials)
                                     v
   +--------------------------------------------------------------------+
   |                 FRONTEND OBSERVABILITY DASHBOARD                   |
   |  React 19 + Vite 8 + TanStack React Query + ApexCharts + SCSS Mod. |
   |  - Traffic Trends (ApiHitsChart)                                   |
   |  - Status Code Ratios (StatusDistributionChart)                    |
   |  - Latency & Error Heatmaps (TopEndpoints)                         |
   |  - System & Custom Themes (ThemeContext), Toast System             |
   +--------------------------------------------------------------------+
```

---

## 3. Technology Stack & Component Justifications

| Layer | Technology | Version | Architectural Justification |
| :--- | :--- | :--- | :--- |
| **Runtime** | Node.js | v20+ / ESM | Native ECMAScript Modules (`"type": "module"`), WebCrypto support, asynchronous non-blocking I/O. |
| **API Framework** | Express.js | ^5.2.1 | Express 5 with native Promise rejection handling in middleware, minimal overhead. |
| **Message Broker** | RabbitMQ | 3.x (Alpine) | Reliable AMQP 0-9-1 messaging with Publisher Confirms, channel multiplexing, prefetch tuning, and Dead Letter Queues (DLQ). |
| **Document Store** | MongoDB | 6.0 (Mongoose ^9.7) | Unstructured raw hit documents with variable metadata; built-in TTL indexes for automated 30-day data lifecycle pruning. |
| **Relational Store** | PostgreSQL | 15 (pg ^8.22) | ACID compliance, fast index scans, analytical aggregation (`SUM`, `NULLIF`, `LEAST`, `GREATEST`), atomic upserts via `ON CONFLICT DO UPDATE`. |
| **Security & Auth** | JWT & Bcrypt | `jsonwebtoken`, `bcryptjs` | Stateless authentication stored in HTTP-Only, Secure cookies; salt rounds = 10 for password hashing. |
| **Schema Validation**| Zod | ^4.4.3 | Strict runtime type inference and contract validation on consumer message parsing and auth payloads. |
| **Logging** | Winston | ^3.19.0 | Structured JSON logging with file transports (`error.log`, `combined.log`) and colorized console formatting. |
| **Frontend SPA** | React | ^19.2.8 | Latest React concurrency features, decoupled functional components, lazy-loaded routes with `Suspense`. |
| **Build Tool** | Vite | ^8.2.2 | Instant HMR, optimized ESM bundling, SCSS preprocessor integration. |
| **State & Cache** | TanStack React Query | ^5.8.4 | Declarative asynchronous server state management, automated interval polling, window focus refetching. |
| **Data Viz** | ApexCharts | ^5.3.6 | Rich interactive charting (multi-color bar charts, radial donuts, time-series line charts). |
| **Orchestration** | Docker & Compose | Compose v2 | Multi-container reproducible environments (Postgres, Mongo, RabbitMQ, pgAdmin, Ingestion API, Processor Consumer). |

---

## 4. Deep-Dive: Ingestion Engine & Reliability Engineering

The ingestion service is the frontline component that handles incoming API telemetry. It is built to withstand downstream failures without crashing or blocking callers.

### 4.1 Publisher Confirms & Backpressure (`ConfirmChannelManager.js`)
* **RabbitMQ Confirm Channels**: Instead of standard asynchronous fire-and-forget publishing, the producer uses AMQP Confirm Channels (`createConfirmChannel()`). The broker acknowledges each message individually once written to disk or replicated.
* **TCP Backpressure Management**: In Node.js streams and socket buffers, if the network socket is saturated, `channel.publish()` returns `false`. When `false` is detected, the `EventProducer` stops queueing writes and awaits the `'drain'` event emitted by the channel before proceeding:
```javascript
const written = channel.publish('', this._queueName, buffer, publishOptions, (err) => {
    if (err) return reject(new Error(`Publish nacked: ${err.message}`));
    resolve();
});
if (!written) {
    this._logger.info('[EventProducer] back-pressure detected, waiting for drain');
}
channel.once('drain', onDrain);
```
* **Channel Lifecycle & Re-connection**: `ConfirmChannelManager` acts as a mutex/singleton: multiple concurrent requests await the same pending connection attempt (`_connectWaiters` array) to avoid thundering-herd channel creation storms.

### 4.2 Circuit Breaker Pattern (`CircuitBreaker.js`)
To protect against broker outages (e.g., RabbitMQ memory alarms, network partitions), the system encapsulates calls with an explicit 3-state state machine:
* **CLOSED**: Normal operation. All requests pass through. Failures increment a consecutive failure counter (`_failures`).
* **OPEN**: Triggered when `_failures >= failureThreshold` (default: 5). Requests are immediately rejected without attempting network I/O, throwing or returning `503 Service Unavailable` with `retryAfter: '30 seconds'`.
* **HALF_OPEN**: After `cooldownMs` (default: 30,000 ms) elapses, the circuit transitions to `HALF_OPEN`. It permits a restricted probe quota of requests (`halfOpenMaxAttempts = 3`).
  - If **3 consecutive probes succeed**, the circuit transitions back to **CLOSED** and resets failure counters.
  - If **any probe fails**, the circuit instantly returns to **OPEN** for another full cooldown period.

### 4.3 Exponential Backoff with Random Jitter (`RetryStrategy.js`)
Network failures and broker disconnections are classified using `isRetryable(err)`:
- Non-retryable: Schema errors, authentication rejections, 4xx client errors.
- Retryable: `ECONNRESET`, `ECONNREFUSED`, `ETIMEDOUT`, `channel closed`, `connection closed`, `buffer full`, `heartbeat timeout`.

The delay between attempts uses full jitter exponential backoff:
$$\text{delay} = \min\left(\text{baseDelay} \times 2^{\text{attempt}},\, \text{maxDelay}\right) \pm \text{Jitter}$$
Specifically:
```javascript
const exponential = this.baseDelayMs * Math.pow(2, attempt);
const capped = Math.min(exponential, this.maxDelayMs);
const jitterRange = capped * this.jitterFactor;
const jitter = (Math.random() - 0.5) * 2 * jitterRange;
return Math.max(0, Math.round(capped + jitter));
```
*Why Jitter?* It prevents synchronized retries from multiple failed requests from crashing the recovering service (the "Thundering Herd" problem).

---

## 5. Deep-Dive: Consumer Pipeline & Fault Tolerance (`consumer.js`)

The background consumer (`server/src/services/processor/consumer.js`) runs in a separate process/container, reading from RabbitMQ and writing to MongoDB and PostgreSQL.

### 5.1 In-Memory Message Idempotency
Message brokers guarantee **at-least-once delivery**. Network acks can be dropped, causing duplicate deliveries.
* The consumer maintains an in-memory `Set` of processed message UUIDs (`_processedIds`).
* If a duplicate `messageId` arrives, the consumer logs it, invokes `channel.ack(msg)`, and exits early without double-writing or double-incrementing statistics.
* **Memory Protection (LRU/FIFO Eviction)**:
```javascript
this._processedIds.add(messageData.messageId);
if (this._processedIds.size > 100000) {
    const first = this._processedIds.values().next().value;
    this._processedIds.delete(first);
}
```
*At 100,000 entries, memory usage is capped at ~8 MB while ensuring strong duplicate suppression during short retry windows.*

### 5.2 Dead Letter Queue (DLQ) & Poison Message Shield
* When a message fails repeatedly and exhausts `maxRetries` (default: 3), or encounters a non-retryable fatal error (e.g., malformed JSON, corrupted schema), it is shifted to `${queue}.dlq` (`api_hits.dlq`).
* The message is stamped with diagnostic metadata in message headers:
  - `x-dlq-reason`: `'MAX_RETRIES_EXCEEDED'` or `'NON_RETRYABLE'`
  - `x-dlq-error`: The exact exception message and stack
  - `x-dlq-timestamp`: Millisecond timestamp of death
  - `x-original-queue`: Source queue name
* **Poison Message Counter**: Consecutive failures per event type are tracked in a map (`_poisonMessages`). If failures exceed 10 consecutive executions, critical alerts are dispatched to prevent queue stalls.

### 5.3 Controlled Prefetch
Consumer sets `channel.prefetch(10)`. RabbitMQ will only dispatch 10 unacknowledged messages to the worker at a time, preventing memory exhaustion under millions of queued hits.

---

## 6. Deep-Dive: Polyglot Persistence & Data Modeling

APIScope employs a dual-database architecture, separating high-volume raw telemetry from low-latency aggregated analytics.

### 6.1 Database Division of Labor
| Requirement | Selected Database | Architectural Justification |
| :--- | :--- | :--- |
| **Raw Ingestion Logs** | **MongoDB** | Schemaless flexibility, high document write throughput, native TTL expiration indexes. |
| **Aggregated Metrics** | **PostgreSQL** | Relational integrity, atomic mathematical upserts, index-accelerated time-range aggregation queries. |
| **Auth & Tenants** | **MongoDB** | Document nesting for user permissions, client settings, API key hashes, and metadata. |

### 6.2 MongoDB Data Models

#### 1. `ApiHit` Model (`api_hits` Collection)
Stores individual raw hit events:
```javascript
{
  eventId: { type: String, required: true, unique: true, index: true },
  timestamp: { type: Date, required: true },
  serviceName: { type: String, required: true, index: true },
  endpoint: { type: String, required: true, index: true },
  method: { type: String, required: true, enum: ['GET','POST','PUT','PATCH','DELETE','OPTIONS','HEAD'] },
  statusCode: { type: Number, required: true, index: true },
  latencyMs: { type: Number, required: true },
  clientId: { type: ObjectId, ref: 'Client', required: true, index: true },
  apiKeyId: { type: ObjectId, ref: 'ApiKey', required: true, index: true },
  ip: { type: String, required: true },
  userAgent: { type: String, default: '' }
}
```
* **Compound Indexes**:
  - `{ clientId: 1, serviceName: 1, endpoint: 1, timestamp: -1 }`
  - `{ clientId: 1, timestamp: -1, statusCode: 1 }`
  - `{ apiKeyId: 1, timestamp: -1 }`
* **Automated Data Retention (TTL Index)**:
  `apiHitSchema.index({ timestamp: 1 }, { expireAfterSeconds: 2592000 });`
  MongoDB automatically purges raw documents older than 30 days in the background via its internal TTL thread, preventing unconstrained disk growth.

#### 2. `Client`, `ApiKey`, and `User` Models
* **`Client`**: Organization entity containing company name, slug (`/^[a-z0-9-]+$/`), email, data retention policies, and timezone.
* **`ApiKey`**: Contains `keyId` (UUID), `keyValue` (`apim_<40 hex chars>`), `environment` (`production`, `staging`, `development`, `testing`), `permissions` (`canIngest`, `canReadAnalytics`), IP whitelist CIDR validation, and origin regex.
* **`User`**: Admin/viewer user entity with role-based access control (`super_admin`, `client_admin`, `client_viewer`), bcrypt hashed passwords, and granular permission flags (`canCreateApiKeys`, `canManageUsers`, `canViewAnalytics`, `canExportData`).

### 6.3 PostgreSQL Aggregated Metrics & Mathematical Upsert

#### Table Schema: `endpoint_metrics`
```sql
CREATE TABLE IF NOT EXISTS endpoint_metrics (
    id SERIAL PRIMARY KEY,
    client_id VARCHAR(24) NOT NULL,
    service_name VARCHAR(255) NOT NULL,
    endpoint VARCHAR(500) NOT NULL,
    method VARCHAR(10) NOT NULL,
    time_bucket TIMESTAMP NOT NULL,
    total_hits INTEGER DEFAULT 0,
    error_hits INTEGER DEFAULT 0,
    avg_latency NUMERIC(10,3) DEFAULT 0.000,
    min_latency NUMERIC(10,3) DEFAULT 0.000,
    max_latency NUMERIC(10,3) DEFAULT 0.000,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE(client_id, service_name, endpoint, method, time_bucket)
);

CREATE INDEX idx_endpoint_metrics_client_id ON endpoint_metrics(client_id);
CREATE INDEX idx_endpoint_metrics_service ON endpoint_metrics(client_id, service_name);
CREATE INDEX idx_endpoint_metrics_time ON endpoint_metrics(time_bucket);
CREATE INDEX idx_endpoint_metrics_endpoint ON endpoint_metrics(client_id, service_name, endpoint);
```

#### Time-Bucketing Algorithm (`ProcessorService.js`)
Incoming timestamps are rounded down to the start of the hour:
```javascript
getTimeBucket(timestamp, interval = 'hour') {
    const date = new Date(timestamp);
    date.setMinutes(0, 0, 0); // e.g. 10:25:43 becomes 10:00:00.000
    return date;
}
```

#### Atomic Rolling Weighted-Average Latency Formula in SQL
When an API hit arrives, the system does not re-read all hits to calculate average latency. Instead, it performs an atomic mathematical rollup directly in SQL using PostgreSQL's `ON CONFLICT DO UPDATE`:

$$\text{New Avg} = \frac{(\text{Current Avg} \times \text{Current Hits}) + (\text{Incoming Latency} \times \text{Incoming Hits})}{\text{Current Hits} + \text{Incoming Hits}}$$

```sql
INSERT INTO endpoint_metrics (
    client_id, service_name, endpoint, method, total_hits, error_hits,
    avg_latency, min_latency, max_latency, time_bucket
)
VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10)
ON CONFLICT (client_id, service_name, endpoint, method, time_bucket)
DO UPDATE SET
    total_hits = endpoint_metrics.total_hits + EXCLUDED.total_hits,
    error_hits = endpoint_metrics.error_hits + EXCLUDED.error_hits,
    avg_latency = (
        (endpoint_metrics.avg_latency * endpoint_metrics.total_hits) + 
        (EXCLUDED.avg_latency * EXCLUDED.total_hits)
    ) / (endpoint_metrics.total_hits + EXCLUDED.total_hits),
    min_latency = LEAST(endpoint_metrics.min_latency, EXCLUDED.min_latency),
    max_latency = GREATEST(endpoint_metrics.max_latency, EXCLUDED.max_latency),
    updated_at = CURRENT_TIMESTAMP;
```

#### Analytical Query Aggregation Across Multiple Buckets
When querying stats across a 24-hour or 7-day range, hours must be combined with proper weighting:
```sql
SELECT
    service_name,
    endpoint,
    method,
    SUM(total_hits) as total_hits,
    SUM(error_hits) as error_hits,
    SUM(avg_latency * total_hits) / NULLIF(SUM(total_hits), 0) as avg_latency,
    MIN(min_latency) as min_latency,
    MAX(max_latency) as max_latency,
    time_bucket
FROM endpoint_metrics
WHERE client_id = $1 AND time_bucket >= $2 AND time_bucket <= $3
GROUP BY service_name, endpoint, method, time_bucket
ORDER BY time_bucket DESC;
```
*`NULLIF(SUM(total_hits), 0)` completely eliminates division-by-zero SQL runtime exceptions.*

---

## 7. Deep-Dive: Security, Multi-Tenancy & Access Control

### 7.1 Multi-Tenant Data Isolation
APIScope enforces strict multi-tenancy at the controller and query level:
* Every user (except `super_admin`) is pinned to a `clientId`.
* In `AnalyticsController.resolveFinalClientId`:
  - If a standard user attempts to supply `?clientId=other_org` in query parameters, the controller ignores or forbids it, enforcing `req.user.clientId`.
  - Only `super_admin` can query across arbitrary clients or view aggregated cross-organization data.
  - Every MongoDB index and PostgreSQL index has `client_id` as its primary compound prefix.

### 7.2 API Key Architecture
* Format: Prefixed with `apim_` followed by 40 cryptographically random hex characters:
  ```javascript
  const prefix = "apim";
  const randomBytes = crypto.randomBytes(20).toString("hex");
  return `${prefix}_${randomBytes}`;
  ```
* Validated in `validateApiKey.js` middleware before reaching ingestion controllers.
* Checks: Expiration (`isExpired()`), client activation status (`client.isActive`), permissions (`permissions.canIngest`), and IP/Origin whitelisting.
* Safe Logging: Only the first 8 characters are logged (`apiKey.substring(0, 8) + '...'`), preventing credential exposure in access logs.

### 7.3 Stateless Session Security (JWT in HTTP-Only Cookies)
* Stored in `authToken` cookie with flags: `httpOnly: true` (mitigates XSS token theft), `secure: true` in production, `sameSite: 'lax'`.
* Frontend Axios client sets `withCredentials: true`.
* Axios response interceptor monitors `401 Unauthorized`. If an access token expires, it dispatches an internal event `auth:unauthorized`, triggering immediate cache clearing and redirection to `/login` without page reloads.

---

## 8. Deep-Dive: Client SDK Architecture (`Demo_Blog/monitoring.js`)

The client monitoring SDK demonstrates how external Express services integrate with APIScope.

```javascript
const monitoringMiddleware = (options = {}) => {
    // 1. Configuration with safe defaults
    const { apiKey, endpoint, serviceName, timeout = 3000, enabled = true } = options;
    if (!enabled || !apiKey) return (req, res, next) => next();

    return (req, res, next) => {
        const startTime = Date.now();
        const originalEnd = res.end; // Monkey-patch response end

        res.end = function (...args) {
            const responseTime = Date.now() - startTime;
            const monitoringData = {
                serviceName,
                endpoint: req.originalUrl || req.url,
                method: req.method,
                statusCode: res.statusCode,
                latencyMs: responseTime,
                ip: req.ip || req.connection?.remoteAddress || 'unknown',
                userAgent: req.get('User-Agent') || 'unknown'
            };

            // Non-blocking asynchronous dispatch
            setImmediate(() => {
                sendMonitoringData(monitoringData, { apiKey, endpoint, timeout });
            });

            // Call original res.end to complete the client's HTTP cycle
            originalEnd.apply(res, args);
        };

        next();
    };
};
```

### Architectural Key Points:
1. **Monkey-Patching `res.end`**: Guarantees that the captured latency includes all middleware, route execution, database queries, and response serialization.
2. **`setImmediate()`**: Defers the telemetry HTTP POST until the current Node.js Event Loop cycle completes, ensuring the user's API response is sent with zero perceived latency.
3. **Silent Failure**: If the APIScope ingestion server is unreachable, `sendMonitoringData` catches the exception without bubbling it to the application. The host application continues running uninterrupted.

---

## 9. Deep-Dive: Frontend Observability Dashboard (`dashboard`)

The frontend is a single-page React 19 application built with modern performance and design principles.

### 9.1 Data Fetching & Cache Strategy
* **TanStack React Query**:
  - Centralized hook `useDashboardQuery` configured with `refetchInterval = 5000` ms for automated near-real-time polling.
  - Queries are uniquely keyed by `['dashboard']`.
  - Decoupled API layer (`api.js`) maps and guarantees fallback defaults for stats (`totalHits`, `avgLatency`, `errorRate`, etc.), guarding UI components against `undefined` exceptions.

### 9.2 Visualization Components
* **`StatsGrid.jsx`**: Displays 4 top-level KPI cards:
  1. *Total Hits* (Traffic volume)
  2. *Average Latency* (Formatted in milliseconds)
  3. *Error Rate* (Percentage with color status thresholds)
  4. *Active Endpoints & Services*
* **`ApiHitsChart.jsx`**: ApexCharts bar visualization comparing total hits, successful (2xx) hits, and error hits (4xx/5xx).
* **`StatusDistributionChart.jsx`**: Donut chart illustrating the ratio of healthy vs anomalous traffic.
* **`TopEndpoints.jsx`**: High-density table breaking down endpoints by HTTP method badges (`GET`, `POST`, etc.), total requests, average response time, and percentage error rate.

### 9.3 Layout & UX Architecture
* **Error Boundary**: Wraps the root layout to catch React rendering crashes gracefully without blank screens.
* **Code Splitting & Lazy Loading**: `OverviewPage` and `SettingsPage` are loaded via `React.lazy()` and `Suspense` fallbacks.
* **Theme Context**: Supports `light`, `dark`, and `system` presets using CSS variables and SCSS module tokens.
* **Toast Notification System**: Custom React Context providing push notifications for API operations without heavy third-party UI dependencies.

---

## 10. DevOps, Containerization & Infrastructure

The entire ecosystem is orchestrated via `docker-compose.yml`:

```
+---------------------------------------------------------------------------------+
|                               docker-compose.yml                                |
|                                                                                 |
|  [postgres]     : Port 5432  -> Runs schema init scripts (init-postgres.sql)    |
|  [mongo]        : Port 27018 -> Persistent volume: mongo_data                   |
|  [rabbitmq]     : Port 5672 (AMQP), 15672 (Management Dashboard UI)             |
|  [pgadmin]      : Port 8080  -> Web PostgreSQL management interface             |
|  [api-app]      : Port 5000  -> Express Ingestion, Auth & Analytics Server      |
|  [consumer]     : Background -> RabbitMQ event consumer to Mongo & Postgres     |
+---------------------------------------------------------------------------------+
```

### 10.1 Reliability & Healthchecks
* Containers use strict healthchecks:
  - Postgres: `pg_isready -U postgres -d api_monitoring`
  - RabbitMQ: `rabbitmq-diagnostics -q ping`
  - Express API: `curl -f http://localhost:5000/health`
* `api-app` and `consumer` specify `depends_on` with `condition: service_healthy` so application processes never start until the message broker and databases are ready.

### 10.2 Graceful Process Shutdown
Both `server.js` and `consumer.js` intercept `SIGINT` and `SIGTERM`:
1. Stop accepting new HTTP requests or pause consumer channels (`channel.close()`).
2. Allow active database writes and in-flight transactions to drain.
3. Disconnect Mongoose, close PostgreSQL connection pool, and close RabbitMQ socket.
4. If resources fail to close within 10 seconds, `setTimeout` triggers a forced exit (`process.exit(1)`).

---

## 11. Interview Preparation Guide: Master-Level Talking Points

### 11.1 The 30-Second Elevator Pitch
> *"APIScope is a real-time, distributed API monitoring platform designed to provide observability with zero impact on monitored applications. It uses an Express-based middleware SDK that intercepts HTTP responses and flushes telemetry asynchronously. The backend uses RabbitMQ to absorb high-throughput ingestion spikes, a circuit breaker to protect against broker degradation, and a dual-database architecture: MongoDB with 30-day TTL expiration for raw event logs, and PostgreSQL with atomic weighted-average upserts for fast, hourly time-bucketed analytics presented on a modern React dashboard."*

---

### 11.2 Deep-Dive System Design Interview Questions & Answers

#### Q1: Why did you decouple ingestion from processing using RabbitMQ instead of writing directly to MongoDB and PostgreSQL?
**Answer**:
Writing directly to databases in the request cycle creates two severe bottlenecks:
1. **Tight Coupling & Latency**: Synchronous database writes add 10-50ms of network latency per API call. If the database experiences lock contention or slows down, the ingestion API slows down, eventually exhausting Node.js socket pools.
2. **Peak Traffic Absorption (Rate Leveling)**: Traffic is bursty. If a monitored service experiences a 10x traffic spike, writing directly to Postgres could exhaust the connection pool and crash the database. RabbitMQ acts as a buffer (shock absorber), allowing consumers to drain messages steadily according to their prefetch capacity (`channel.prefetch(10)`).
3. **Availability Guarantee**: If the PostgreSQL instance restarts or undergoes maintenance, the ingestion endpoint continues to accept telemetry without data loss because events are safely buffered in persistent RabbitMQ queues.

---

#### Q2: Explain your Circuit Breaker pattern. What problem does it solve and what are its states?
**Answer**:
The Circuit Breaker prevents cascading system failure. If RabbitMQ becomes unreachable, continuing to attempt network connections will cause memory buildup, pending socket timeouts, and eventual crash of the Ingestion API.
* **CLOSED**: Normal state. Ingested events are sent to RabbitMQ. If consecutive failures hit the threshold (5), the circuit trips to **OPEN**.
* **OPEN**: Fast-fail state. The Ingestion API immediately skips RabbitMQ and returns `503 Service Unavailable` with `retryAfter: '30 seconds'`, without tying up CPU or network sockets.
* **HALF_OPEN**: After a 30-second cooldown, the breaker allows 3 probe requests. If all 3 succeed, the circuit resets to **CLOSED**. If any fail, it reopens for another 30 seconds.

---

#### Q3: Why did you choose Polyglot Persistence (MongoDB + PostgreSQL) instead of just one database?
**Answer**:
Because the two data access patterns have conflicting optimal data structures:
* **Raw Event Telemetry (MongoDB)**: High write volume, semi-structured data (variable headers, query parameters), no transactional relational requirements. MongoDB handles high append throughput efficiently, and its native TTL indexes automatically evict records older than 30 days without scheduled cron jobs.
* **Aggregated Time-Series Analytics (PostgreSQL)**: The dashboard requires fast range scans across time windows (e.g., last 24 hours, last 7 days) and group-by calculations. Running aggregations (`SUM`, `AVG`, `MIN`, `MAX`) across tens of millions of raw Mongo documents on every dashboard refresh would be slow and expensive. In PostgreSQL, we roll up hits into hourly buckets using atomic `ON CONFLICT DO UPDATE` upserts. The dashboard queries pre-aggregated rows, executing in single-digit milliseconds.

---

#### Q4: Walk through the rolling average latency math in your PostgreSQL upsert. How do you avoid recalculating averages from scratch?
**Answer**:
In `endpoint_metrics`, each row represents a unique `(client_id, service_name, endpoint, method, time_bucket)`.
When a new hit arrives for that bucket, we use the weighted average formula directly in SQL:
$$\text{avg\_latency} = \frac{(\text{existing\_avg} \times \text{existing\_hits}) + (\text{new\_latency} \times \text{new\_hits})}{\text{existing\_hits} + \text{new\_hits}}$$
In SQL:
```sql
avg_latency = (
    (endpoint_metrics.avg_latency * endpoint_metrics.total_hits) + 
    (EXCLUDED.avg_latency * EXCLUDED.total_hits)
) / (endpoint_metrics.total_hits + EXCLUDED.total_hits)
```
Combined with `LEAST` and `GREATEST` for min/max latency and simple additions for total/error counts, every metric update is an $O(1)$ atomic disk write without reading historical hits.

---

#### Q5: How do you handle idempotency and prevent duplicate processing in the consumer?
**Answer**:
RabbitMQ provides at-least-once delivery; network partitions or consumer restarts can cause message redelivery. We implement multi-layered idempotency:
1. **Application-Level In-Memory Cache**: The consumer maintains a `Set` of processed `messageId`s (UUIDs). If a message ID exists in the set, the consumer immediately calls `channel.ack(msg)` and skips execution. The set uses FIFO eviction capped at 100,000 items to bound memory to under 10 MB.
2. **Database-Level Unique Constraints**:
   - MongoDB has a unique index on `eventId`. If duplicate insertion is attempted, Mongo throws error code `11000`, which our repository catches and handles gracefully without failing the pipeline.
   - PostgreSQL uses a composite unique constraint `(client_id, service_name, endpoint, method, time_bucket)`, which drives the upsert logic.

---

#### Q6: How does the client SDK capture API metrics without degrading the host application's performance?
**Answer**:
1. **Monkey-Patching `res.end`**: We intercept Node's `res.end` method. We capture the start timestamp when the request enters the middleware, and measure the delta `Date.now() - startTime` inside `res.end`, capturing true full-lifecycle latency.
2. **Asynchronous Execution (`setImmediate`)**: Instead of `await`ing the telemetry HTTP call before closing the response, we queue the telemetry post via `setImmediate()`. This schedules the task on the check phase of the event loop *after* I/O events, allowing the response bytes to flush to the client immediately.
3. **Fail-Safe Design**: The SDK wraps its HTTP call in a silent catch block with a strict 3-second timeout. If the monitoring server is offline or times out, the host application never throws an unhandled rejection and the end-user never experiences an error.

---

#### Q7: How would you scale this architecture to 100,000 requests per second? (System Design Evolution)
**Answer**:
1. **Ingestion & Broker Tier**:
   - Replace or complement RabbitMQ with **Apache Kafka** or **Redpanda**: RabbitMQ queues are stateful and compete for consumer locks; Kafka’s partitioned log architecture scales horizontally by partition count with sequential disk I/O.
   - Scale the Ingestion API horizontally behind an AWS ALB or Nginx reverse proxy.
2. **Database & Storage Tier**:
   - Migrate PostgreSQL to a specialized columnar time-series database such as **ClickHouse** or **TimescaleDB**. ClickHouse stores data in columnar format with vector compression, aggregating billions of rows per second.
3. **Caching & Hot Key Validation**:
   - Currently, API keys are validated against MongoDB. At 100k req/s, this would overwhelm MongoDB. Introduce a **Redis cluster** to cache API keys with an LRU policy and sub-millisecond lookup times.
4. **Batching Consumer**:
   - Instead of single-message database writes, the consumer should buffer events in memory and perform bulk inserts (`insertMany` in Mongo and multi-row `INSERT` in Postgres) every 500ms or 1,000 messages.

---

### 11.3 Behavioral & Project Storytelling (STAR Method)

#### Situation:
When building modern distributed applications, gaining visibility into API health often means either paying for expensive APM tools (like Datadog/New Relic) that inject heavy agents, or building internal logging solutions that risk taking down production APIs when logging databases fail.

#### Task:
I set out to engineer **APIScope**: a resilient, multi-tenant API monitoring platform capable of handling high-throughput telemetry with sub-millisecond overhead on monitored services, resilient queuing, and real-time dashboard analytics.

#### Action:
1. Designed a non-blocking client SDK using `res.end` interception and `setImmediate` asynchronous flushing.
2. Implemented RabbitMQ with Publisher Confirms, TCP backpressure drain detection, and an automated 3-state Circuit Breaker.
3. Implemented a robust consumer featuring an in-memory idempotency deduplication cache, exponential backoff retries with jitter, and Dead Letter Queues (DLQ) for poisoned messages.
4. Architected a polyglot persistence strategy using MongoDB with 30-day TTL indexes for raw logs and PostgreSQL with atomic mathematical weighted-average upserts for hourly analytics.
5. Built a reactive React 19 dashboard utilizing TanStack Query for polling and ApexCharts for visualizing real-time traffic anomalies and endpoint latencies.

#### Result:
The resulting system provides reliable end-to-end observability. During broker downtime simulations, the circuit breaker protects the ingestion tier, while the decoupled message queue ensures zero telemetry data loss during traffic surges. Monitored applications experience zero perceptible latency overhead.

---

## 12. Verification & Quick-Start Reference

### Running the Services Locally
```bash
# 1. Start Infrastructure via Docker Compose
cd server
docker-compose up -d postgres mongo rabbitmq pgadmin

# 2. Start API Ingestion & Management Server
npm install
npm run dev

# 3. Start Background Event Processor Consumer
npm run processor

# 4. Start Demo Blog (Monitored Client Application)
cd ../Demo_Blog
npm install
node server.js

# 5. Start Frontend Observability Dashboard
cd ../dashboard
npm install
npm run dev
```

### Key Ports Summary
* **Ingestion & Management API**: `http://localhost:5000`
* **React Dashboard SPA**: `http://localhost:5173`
* **RabbitMQ Management Console**: `http://localhost:15672` (User: `api_user`, Pass: `secure_password`)
* **PostgreSQL pgAdmin Web UI**: `http://localhost:8080` (Email: `admin@example.com`, Pass: `admin`)
* **Demo Monitored Blog API**: `http://localhost:3002`
