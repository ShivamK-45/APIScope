
# APIScope

### Real-Time Distributed API Monitoring & Observability Platform

APIScope is a distributed, multi-tenant API monitoring platform built to track API performance, analyze traffic, and identify endpoint failures.

It uses an event-driven architecture with RabbitMQ for asynchronous telemetry processing, MongoDB for raw event storage, and PostgreSQL for aggregated analytics.

## Features

- Near-real-time API monitoring and endpoint analytics.
- Request throughput, response latency, and error rate tracking.
- Non-blocking monitoring SDK for Express applications.
- Asynchronous event processing using RabbitMQ.
- Circuit breaker, exponential backoff, and dead letter queues.
- Multi-tenant architecture with role-based access control.
- Secure API key and JWT authentication.
- Interactive dashboard with automatic data refresh.

## System Architecture

<p align="center">
  <img src="./docs/diagrams/system-architecture.svg" width="95%" alt="System Architecture" />
</p>

### Workflow

1. The monitoring SDK captures HTTP request and response metrics.
2. The ingestion service validates and publishes telemetry to RabbitMQ.
3. Background consumers process events asynchronously.
4. MongoDB stores raw events, while PostgreSQL maintains aggregated metrics.
5. The analytics API delivers tenant-scoped metrics to the React dashboard.

## Technology Stack

<p>
  <img src="https://skillicons.dev/icons?i=js,nodejs,express,react,vite,sass,mongodb,postgres,rabbitmq,docker" alt="Technology Stack" />
</p>

| Layer | Technologies |
|---|---|
| Frontend | React, Vite, SCSS |
| Backend | Node.js, Express.js |
| Message Broker | RabbitMQ |
| Databases | MongoDB, PostgreSQL |
| State Management | TanStack React Query |
| Visualization | ApexCharts |
| Authentication | JWT, bcrypt, API Keys |
| Validation & Logging | Zod, Winston |
| Infrastructure | Docker, Docker Compose |

## Engineering Highlights

### Non-Blocking Monitoring SDK

Intercepts `res.end()` to capture request metadata and response latency. Telemetry is dispatched asynchronously using `setImmediate()` to minimize impact on monitored applications.

### Event-Driven Processing

RabbitMQ decouples telemetry ingestion from database operations. Publisher confirmations, persistent messages, backpressure handling, and controlled consumer prefetch improve processing reliability.

### Circuit Breaker

Protects the ingestion service from cascading failures during message broker outages.

<p align="center">
  <img src="./docs/diagrams/circuit-breaker.svg" width="90%" alt="Circuit Breaker" />
</p>

| State | Behavior |
|---|---|
| CLOSED | Normal request processing |
| OPEN | Requests fail fast |
| HALF_OPEN | Limited requests test broker recovery |

### Fault Tolerance

- Exponential backoff with randomized jitter.
- Dead Letter Queue for failed messages.
- Bounded in-memory message deduplication.
- Infrastructure health checks and graceful shutdown.

## Database Architecture

APIScope uses polyglot persistence to separate raw telemetry from analytical workloads.

<p align="center">
  <img src="./docs/diagrams/database-architecture.svg" width="90%" alt="Database Architecture" />
</p>

| Database | Responsibility |
|---|---|
| MongoDB | Raw telemetry, users, organizations, and API keys |
| PostgreSQL | Hourly aggregated metrics and endpoint analytics |

MongoDB automatically expires raw telemetry after 30 days using TTL indexes. PostgreSQL uses atomic upserts and rolling weighted averages to update metrics without repeatedly scanning historical events.

## Dashboard

The dashboard provides:

- Total API requests and traffic trends.
- Average response latency and error rates.
- HTTP status code distribution.
- Endpoint-level performance metrics.
- Automatic refresh every 5 seconds.
- Light, dark, and system themes.

<!-- Add dashboard screenshots here
![Dashboard](./docs/images/dashboard.png)
-->

## Security

- API key-based telemetry authentication.
- JWT authentication using HTTP-only cookies.
- Tenant-scoped database queries.
- IP and origin whitelisting.
- Role-based access control.

| Role | Access |
|---|---|
| super_admin | Platform-wide administration |
| client_admin | Organization management |
| client_viewer | Restricted analytics access |

## Project Structure

```text
APIScope/
├── server/          # Backend and event consumer
├── dashboard/       # React dashboard
├── Demo_Blog/       # Sample monitored application
├── docs/
│   └── diagrams/    # Architecture diagrams
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- Node.js v20+
- Docker and Docker Compose
- Git

### 1. Clone the repository

```bash
git clone https://github.com/ShivamK-45/APIScope.git
cd APIScope
```

### 2. Start infrastructure

```bash
cd server
docker-compose up -d postgres mongo rabbitmq pgadmin
```

### 3. Start backend

Configure the required environment variables before starting.

```bash
npm install
npm run dev
```

### 4. Start background consumer

```bash
cd server
npm run processor
```

### 5. Start demo application

```bash
cd Demo_Blog
npm install
node server.js
```

### 6. Start dashboard

```bash
cd dashboard
npm install
npm run dev
```

Run the consumer, demo application, and dashboard in separate terminals from the project root.

## Local Services

| Service | URL |
|---|---|
| Dashboard | http://localhost:5173 |
| Backend API | http://localhost:5000 |
| Demo Application | http://localhost:3002 |
| RabbitMQ Management | http://localhost:15672 |
| pgAdmin | http://localhost:8080 |

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/hit` | Submit telemetry |
| GET | `/api/analytics/dashboard` | Dashboard analytics |
| GET | `/api/analytics/stats` | Aggregated metrics |
| GET | `/health` | Service health check |

## Author

**Shivam Kalekar**

[GitHub](https://github.com/ShivamK-45)
