
# APIScope

### Real-Time Distributed API Monitoring & Observability Platform

APIScope is a distributed, multi-tenant API monitoring platform designed to track application performance, analyze API traffic, and identify endpoint failures.

The platform uses an event-driven architecture to decouple telemetry ingestion from background processing, allowing applications to report performance metrics without blocking their request-response lifecycle.

It combines asynchronous message processing, fault-tolerant infrastructure, and a dual-database architecture to provide near-real-time operational insights through an interactive dashboard.

---

## Features

### API Monitoring & Analytics

- Near-real-time API request monitoring.
- Request throughput and traffic analysis.
- Average, minimum, and maximum response latency.
- HTTP status code distribution.
- Endpoint-level performance analysis.
- Error rate tracking and service-level insights.
- Automatic dashboard refresh every 5 seconds.

### Distributed Event Processing

- Asynchronous telemetry ingestion using RabbitMQ.
- Independent ingestion and background processing services.
- Persistent messages with publisher confirmations.
- Controlled message consumption using prefetch.
- Non-blocking client-side telemetry collection.

### Reliability & Fault Tolerance

- Three-state circuit breaker.
- Exponential backoff with randomized jitter.
- Dead Letter Queue (DLQ) for failed messages.
- TCP backpressure management.
- Bounded in-memory duplicate message detection.
- Graceful shutdown and infrastructure health checks.

### Security & Multi-Tenancy

- Organization-level data isolation.
- API key-based authentication for monitored services.
- JWT authentication using HTTP-only cookies.
- Role-based access control (RBAC).
- API key expiration and permission management.
- IP and origin whitelisting.
- Password hashing using bcrypt.

---

## System Architecture

APIScope follows an event-driven architecture that separates telemetry ingestion, event processing, data persistence, and analytics.

<p align="center">
  <img src="./docs/diagrams/system-architecture.svg" width="95%" alt="APIScope System Architecture" />
</p>

### Request Lifecycle

1. The monitoring SDK intercepts the HTTP response of a monitored application and captures request metadata.
2. Telemetry is dispatched asynchronously to the ingestion service.
3. The ingestion service validates the API key and incoming payload.
4. Valid events are published to RabbitMQ using publisher confirmations.
5. The background consumer processes queued events independently.
6. Raw telemetry is stored in MongoDB, while aggregated metrics are maintained in PostgreSQL.
7. The analytics service retrieves tenant-scoped metrics and exposes them to the dashboard.

---

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, Vite, SCSS |
| State Management | TanStack React Query |
| Data Visualization | ApexCharts |
| Backend | Node.js, Express.js |
| Message Broker | RabbitMQ |
| Document Database | MongoDB, Mongoose |
| Relational Database | PostgreSQL, node-postgres |
| Authentication | JWT, bcrypt, API Keys |
| Schema Validation | Zod |
| Logging | Winston |
| Infrastructure | Docker, Docker Compose |
| Database Administration | pgAdmin |

### Languages & Frameworks

<p>
  <img src="https://skillicons.dev/icons?i=js,nodejs,express,react,vite,sass" alt="Languages and Frameworks" />
</p>

### Databases & Infrastructure

<p>
  <img src="https://skillicons.dev/icons?i=mongodb,postgres,rabbitmq,docker" alt="Databases and Infrastructure" />
</p>

### Development Tools

<p>
  <img src="https://skillicons.dev/icons?i=git,github,postman,vscode" alt="Development Tools" />
</p>

---

## Engineering Highlights

### 1. Non-Blocking Monitoring SDK

The monitoring middleware integrates with external Express applications by intercepting the `res.end()` method.

It captures:

- Service name and endpoint
- HTTP request method
- Response status code
- Response latency
- Client IP address
- User agent

Telemetry is dispatched using `setImmediate()`, keeping the network request to APIScope outside the synchronous response lifecycle.

If the monitoring service becomes unavailable, telemetry failures are handled without propagating errors to the monitored application.

### 2. Event-Driven Architecture

RabbitMQ acts as an intermediary between the ingestion service and background consumer.

This architecture provides:

- Independent ingestion and processing workloads.
- Buffering during traffic spikes.
- Reduced coupling between ingestion and database operations.
- Controlled processing through consumer prefetch.
- Persistent event delivery with publisher confirmations.

The ingestion endpoint returns `202 Accepted` after successful event publication rather than waiting for database processing.

### 3. Circuit Breaker Pattern

A three-state circuit breaker protects the ingestion service from repeated message broker failures.

<p align="center">
  <img src="./docs/diagrams/circuit-breaker.svg" width="95%" alt="Circuit Breaker State Diagram" />
</p>

| State | Behavior |
|---|---|
| CLOSED | Requests are processed normally |
| OPEN | Requests fail fast without contacting the broker |
| HALF_OPEN | Limited probe requests test broker recovery |

Default configuration:

| Parameter | Value |
|---|---|
| Failure Threshold | 5 consecutive failures |
| Recovery Cooldown | 30 seconds |
| Half-Open Probe Limit | 3 requests |

### 4. Publisher Confirms & Backpressure

The ingestion service uses RabbitMQ Confirm Channels to receive acknowledgements for published messages.

When the underlying network buffer becomes saturated, the producer waits for the channel's `drain` event before continuing.

This prevents uncontrolled message publishing and reduces memory pressure during high-volume ingestion.

### 5. Retry Strategy & Dead Letter Queue

Transient failures are handled using exponential backoff with randomized jitter.

```text
Retry Delay = min(Base Delay × 2^Attempt, Max Delay) + Jitter
```

Randomized jitter reduces synchronized retries from multiple failed requests during infrastructure recovery.

Messages that exhaust their retry attempts or encounter non-retryable failures are routed to the Dead Letter Queue.

```text
Main Queue        : api_hits
Dead Letter Queue : api_hits.dlq
```

Failed messages retain diagnostic metadata for troubleshooting.

### 6. Message Deduplication

RabbitMQ provides at-least-once delivery, which means messages may occasionally be delivered more than once.

APIScope implements duplicate suppression using:

- An in-memory cache of processed message IDs.
- FIFO eviction with a maximum of 100,000 entries.
- Unique event identifiers in MongoDB.
- Controlled message acknowledgement.

The in-memory cache reduces duplicate processing during retry windows while maintaining bounded memory usage.

### 7. Controlled Message Consumption

The background consumer uses RabbitMQ prefetch to limit the number of unacknowledged messages.

```javascript
channel.prefetch(10);
```

This prevents the consumer from receiving more messages than it can process efficiently and helps maintain predictable resource usage.

---

## Database Architecture

APIScope uses polyglot persistence to separate high-volume raw telemetry from aggregated analytical workloads.

<p align="center">
  <img src="./docs/diagrams/database-architecture.svg" width="95%" alt="APIScope Database Architecture" />
</p>

### MongoDB

MongoDB stores raw telemetry events and application management data.

| Data Model | Purpose |
|---|---|
| ApiHit | Individual API telemetry events |
| Client | Organization and tenant information |
| ApiKey | Authentication and access configuration |
| User | User accounts, roles, and permissions |

Raw telemetry uses a TTL index configured for automatic expiration after 30 days.

```javascript
apiHitSchema.index(
  { timestamp: 1 },
  { expireAfterSeconds: 2592000 }
);
```

This automatically removes expired telemetry documents and helps control storage growth.

### PostgreSQL

PostgreSQL stores pre-aggregated endpoint metrics in hourly time buckets.

The `endpoint_metrics` table maintains:

- Total request count
- Error request count
- Average latency
- Minimum latency
- Maximum latency
- Service name
- Endpoint and HTTP method
- Client identifier
- Hourly time bucket

Metrics are updated using atomic PostgreSQL upserts with `ON CONFLICT DO UPDATE`.

Each metric bucket is identified by a composite unique constraint consisting of:

```text
client_id
service_name
endpoint
method
time_bucket
```

### Rolling Weighted Average

Instead of recalculating latency from historical events, APIScope updates the aggregated average incrementally.

```text
New Average =

(Current Average × Current Hits + Incoming Latency × Incoming Hits)
------------------------------------------------------------------
                 Current Hits + Incoming Hits
```

This allows aggregated metrics to be updated without scanning historical telemetry for every incoming event.

### Database Responsibilities

| Requirement | Database |
|---|---|
| Raw telemetry ingestion | MongoDB |
| Automatic data expiration | MongoDB |
| User and organization management | MongoDB |
| API key management | MongoDB |
| Hourly metric aggregation | PostgreSQL |
| Analytical queries | PostgreSQL |
| Atomic metric updates | PostgreSQL |

---

## Observability Dashboard

The React dashboard provides an interactive interface for monitoring application health and API performance.

| Metric | Description |
|---|---|
| Total Hits | Total number of monitored API requests |
| Average Latency | Average API response time in milliseconds |
| Error Rate | Percentage of failed API requests |
| Active Endpoints | Monitored endpoints and services |
| Traffic Trends | Request volume over time |
| Status Distribution | Distribution of successful and failed requests |
| Endpoint Performance | Request count, latency, and error rate by endpoint |

The frontend uses TanStack React Query for automated polling, caching, and server-state management.

Additional frontend features include:

- Light, dark, and system themes.
- Lazy-loaded routes.
- React error boundaries.
- Toast notifications.
- Interactive charts using ApexCharts.

<!--
Uncomment this section after adding dashboard screenshots.

## Screenshots

### Observability Dashboard

<p align="center">
  <img src="./docs/images/dashboard.png" width="100%" alt="APIScope Dashboard" />
</p>

### Endpoint Performance Analytics

<p align="center">
  <img src="./docs/images/endpoint-analytics.png" width="100%" alt="Endpoint Analytics" />
</p>

### API Key Management

<p align="center">
  <img src="./docs/images/api-key-management.png" width="100%" alt="API Key Management" />
</p>

### RabbitMQ Message Processing

<p align="center">
  <img src="./docs/images/rabbitmq.png" width="100%" alt="RabbitMQ Management" />
</p>
-->

---

## Security & Multi-Tenant Access Control

APIScope isolates data across organizations using tenant-scoped authentication and database queries.

### Role-Based Access Control

| Role | Access Scope |
|---|---|
| super_admin | Platform-wide administration and cross-tenant access |
| client_admin | Organization-level administration and management |
| client_viewer | Restricted organization-level analytics access |

Individual permissions control operations such as API key creation, user management, analytics access, and data export.

### API Key Authentication

Monitored applications authenticate using API keys passed through the `x-api-key` request header.

API key validation includes:

- Key expiration checks.
- Organization activation status.
- Ingestion permissions.
- IP address whitelisting.
- Origin validation.

### Session Authentication

Dashboard authentication uses JWT tokens stored in HTTP-only cookies.

Security mechanisms include:

- HTTP-only cookies.
- Secure cookies in production.
- SameSite cookie configuration.
- Password hashing using bcrypt.
- Tenant-scoped authorization.
- Restricted credential logging.

---

## Project Structure

```text
APIScope/
│
├── server/
│   ├── src/
│   │   └── services/
│   │       └── processor/
│   │           └── consumer.js
│   ├── docker-compose.yml
│   └── package.json
│
├── dashboard/
│   ├── src/
│   └── package.json
│
├── Demo_Blog/
│   ├── monitoring.js
│   ├── server.js
│   └── package.json
│
├── docs/
│   ├── diagrams/
│   │   ├── system-architecture.svg
│   │   ├── circuit-breaker.svg
│   │   └── database-architecture.svg
│   │
│   └── images/
│
├── .gitignore
└── README.md
```

| Directory | Responsibility |
|---|---|
| server | Ingestion API, authentication, analytics, and background processing |
| dashboard | React-based observability dashboard |
| Demo_Blog | Sample monitored application demonstrating SDK integration |
| docs | Architecture diagrams and project documentation |

---

## Getting Started

### Prerequisites

Ensure the following tools are installed:

- Node.js v20 or later
- npm
- Docker
- Docker Compose
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/ShivamK-45/APIScope.git
cd APIScope
```

### 2. Start Infrastructure

```bash
cd server

docker-compose up -d postgres mongo rabbitmq pgadmin
```

This starts the required database and message broker services.

### 3. Start the Backend Server

Configure the required environment variables for MongoDB, PostgreSQL, RabbitMQ, and JWT authentication before starting the server.

```bash
npm install
npm run dev
```

### 4. Start the Background Consumer

Open a separate terminal from the project root.

```bash
cd server
npm run processor
```

### 5. Start the Demo Application

Open another terminal from the project root.

```bash
cd Demo_Blog

npm install
node server.js
```

### 6. Start the Dashboard

Open another terminal from the project root.

```bash
cd dashboard

npm install
npm run dev
```

### 7. Access the Application

Open the dashboard in your browser:

```text
http://localhost:5173
```

---

## Local Services

| Service | Address |
|---|---|
| React Dashboard | http://localhost:5173 |
| Ingestion & Management API | http://localhost:5000 |
| Demo Blog API | http://localhost:3002 |
| RabbitMQ Management | http://localhost:15672 |
| pgAdmin | http://localhost:8080 |
| PostgreSQL | localhost:5432 |
| MongoDB | localhost:27018 |
| RabbitMQ AMQP | localhost:5672 |

---

## API Reference

### Core Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/hit` | Submit API telemetry |
| GET | `/api/analytics/dashboard` | Retrieve dashboard analytics |
| GET | `/api/analytics/stats` | Retrieve aggregated statistics |
| GET | `/health` | Backend health check |

### Submit Telemetry

```http
POST /api/hit
Content-Type: application/json
x-api-key: YOUR_API_KEY
```

Example request body:

```json
{
  "serviceName": "blog-api",
  "endpoint": "/api/posts",
  "method": "GET",
  "statusCode": 200,
  "latencyMs": 45,
  "ip": "127.0.0.1",
  "userAgent": "Mozilla/5.0"
}
```

Successful ingestion returns:

```http
HTTP/1.1 202 Accepted
```

Telemetry is processed asynchronously by the background consumer.

---

## Infrastructure & Deployment

The infrastructure is managed using Docker Compose.

The containerized environment includes:

| Container | Responsibility |
|---|---|
| PostgreSQL | Aggregated analytical metrics |
| MongoDB | Raw telemetry and application data |
| RabbitMQ | Asynchronous message processing |
| pgAdmin | PostgreSQL administration |
| Ingestion API | Telemetry ingestion and management |
| Consumer | Background event processing |

### Health Checks

Service health checks ensure that dependent infrastructure is available before application containers start.

### Graceful Shutdown

Both the API server and consumer handle `SIGINT` and `SIGTERM` signals to support graceful shutdown.

The shutdown process includes:

1. Stop accepting new requests or pause message consumption.
2. Allow active database operations to complete.
3. Close MongoDB and PostgreSQL connections.
4. Close RabbitMQ channels and connections.
5. Terminate the application process.

---

## Design Decisions

| Decision | Rationale |
|---|---|
| RabbitMQ over synchronous database writes | Decouples ingestion from processing and buffers traffic spikes |
| MongoDB for raw telemetry | Flexible document structure and automatic TTL expiration |
| PostgreSQL for analytics | Atomic upserts and efficient indexed analytical queries |
| Hourly time buckets | Reduces repeated aggregation of historical events |
| Circuit breaker | Prevents cascading failures during broker outages |
| Publisher confirms | Provides acknowledgement of message publication |
| Exponential backoff with jitter | Reduces synchronized retry pressure |
| Controlled consumer prefetch | Limits unacknowledged messages and memory pressure |
| Tenant-scoped queries | Maintains organization-level data isolation |
| Docker Compose | Provides a reproducible multi-service environment |

---

## Future Improvements

- Horizontal scaling of ingestion services and consumers.
- Redis-based API key caching.
- Batch processing and bulk database writes.
- Configurable monitoring alerts and notifications.
- Persistent end-to-end event deduplication.
- Evaluation of Kafka or Redpanda for higher-volume event streaming.
- Evaluation of TimescaleDB or ClickHouse for large-scale time-series analytics.

---

## Author

**Shivam Kalekar**

[GitHub](https://github.com/ShivamK-45)
