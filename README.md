<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/mark-dark.svg">
    <img src="docs/assets/mark-light.svg" alt="" width="72" height="72" align="absmiddle">
  </picture>
  &nbsp;Synkro
</h1>

<p align="center"><strong>Inventory and order management split into five backend services and three frontends, joined by HTTP, gRPC and RabbitMQ.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-666660?style=flat-square&amp;labelColor=111111" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/backends-Rust%20%C2%B7%20Go%20%C2%B7%20TypeScript%20%C2%B7%20Python-666660?style=flat-square&amp;labelColor=111111" alt="Backends: Rust, Go, TypeScript, Python">
</p>

<p align="center"><a href="#quick-start"><strong>Quick Start</strong></a> · <a href="#services">Services</a> · <a href="#limits">Limits</a> · <a href="#architecture">Architecture</a> · <a href="#deployment">Deployment</a></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-dark.svg">
    <img src="docs/assets/hero-light.svg" alt="Five segments of one shallow arc, labelled predictions, gateway, logistics, inventory and notification. Low half rings above them are calls. Thin ones, labelled token check, join gateway to predictions, to logistics and to inventory. One magenta one, labelled grpc, joins logistics to inventory. Notification has none." width="880">
  </picture>
</p>

<p align="center"><sub>Each half ring is a call the <a href="#services">Services</a> table states. Thin: a service checking a token at <code>api-gateway-auth</code> over HTTP. Magenta: <code>logistics-engine</code> reserving stock in <code>inventory-sync-service</code> over gRPC. <code>notification-service</code> has none: the table names no caller for its HTTP API.</sub></p>

Synkro is a microservice-based inventory management and prediction system. It tracks stock, orders, payments and shipping, and forecasts demand from the same data.

The work is split by job and by language. A NestJS gateway issues and checks tokens, a Rust engine owns orders, a Go service owns stock, a Bun service sends notifications and a FastAPI service runs the forecasts. Three frontends sit on top: a landing page, a login app and a dashboard.

## Services

| Service | Built with | What it does |
|---|---|---|
| [`api-gateway-auth`](api-gateway-auth) | NestJS, TypeORM, PostgreSQL | Registers users, logs them in, issues JWTs and answers `POST /auth/validate-token`. `logistics-engine`, `inventory-sync-service` and `ai-ml-predictions` call that route to check a bearer token. |
| [`logistics-engine`](logistics-engine) | Rust, Axum, SQLx, tonic, lapin | REST API for customers, warehouses, inventory, orders, payments and shipping, plus an `OrderService` over gRPC. Reserves stock in `inventory-sync-service` over gRPC when an order is created and releases it when the order is cancelled. Publishes `order.created`, `order.status.*` and `order.cancelled` to RabbitMQ. |
| [`inventory-sync-service`](inventory-sync-service) | Go, Gin, gRPC, sqlx | Items, stock levels, allocations and reservations, over gRPC and REST. By default it connects to the same `logistics_engine` database as the engine. |
| [`notification-service`](notification-service) | Bun, Elysia, amqplib | Takes events on `POST /api/v1/events` and routes each one to per-channel RabbitMQ queues (email, push, in-app, SMS, webhook) with a dead-letter queue. Handlers cover SendGrid email, Firebase push and WebSocket. |
| [`ai-ml-predictions`](ai-ml-predictions) | FastAPI, scikit-learn, MLflow, Redis | Demand, stockout and stock-optimisation predictions. Reads history straight from the logistics database and keeps its own PostgreSQL for results. |
| [`frontend-landing`](frontend-landing) | Astro | Marketing site. |
| [`frontend-auth`](frontend-auth) | Vue, Vite | Login, registration and profile against the gateway. |
| [`frontend-dashboard`](frontend-dashboard) | Next.js | Analytics pages and a backoffice over the REST APIs. |

## Quick Start

### Prerequisites

- Docker and Docker Compose for local development
- Kubernetes cluster for production deployment
- Node.js 18+ for frontend development
- Python 3.9+ for ML service development

### Kubernetes Deployment

```bash
# Deploy to development environment
kubectl apply -k k8s/overlays/development/

# Verify the deployment
kubectl get all -n development
```

For a local run without Kubernetes, read [`run-local.sh`](run-local.sh). It brings up the gateway's PostgreSQL with Docker Compose, then starts the gateway, the three frontends and each backend whose toolchain is installed.

## Limits

- No CI. No workflow runs on push, so nothing here is checked automatically.
- No throughput, latency or uptime figure is measured in this repository.
- `logistics-engine` publishes order events to the `order_events` exchange, and no service in this repository consumes that exchange. `notification-service` reads its own `notifications` exchange, fed through its HTTP API.
- The kustomize base in `k8s/` covers the gateway, predictions, notifications, the frontends, PostgreSQL and ELK. `logistics-engine` and `inventory-sync-service` ship their own `k8s-deployment.yaml` and are not in that base.

## Features

- **Inventory Management** - Track inventory levels across multiple warehouses
- **Order Processing** - Manage orders and track fulfillment status
- **AI-Powered Forecasting** - Predict demand and optimize stock levels
- **Real-time Notifications** - Get alerts for low stock and other events
- **Role-Based Access Control** - Manage user permissions securely
- **Comprehensive Analytics** - Make data-driven decisions

## System Status

| Component | Status | Description |
|-----------|--------|-------------|
| Frontend Dashboard | ✅ Complete | Next.js application with Atomic Design and Neobrutalism |
| Frontend Auth | ✅ Complete | Vite-based authentication frontend |
| Frontend Landing | ✅ Complete | Astro-based marketing site |
| API Gateway & Auth | ✅ Complete | NestJS application handling authentication and API routing |
| AI/ML Service | ✅ Complete | Python/FastAPI service for demand forecasting |
| Notification Service | ✅ Complete | Multi-channel event-driven notification system with RabbitMQ |
| Observability Stack | ✅ Complete | ELK Stack for logging and monitoring |
| Data Layer | ✅ Complete | PostgreSQL, Redis, and Elasticsearch |

## Architecture

Synkro follows a microservice architecture with several interconnected components:

```
Frontend Layer → API Gateway → Backend Services → Data Layer
                     ↓
              Observability Stack
```

The system is designed for scalability, resilience, and maintainability.

For detailed architecture information, see [ARCHITECTURE.md](ARCHITECTURE.md).

## Deployment

Synkro is deployed using Kubernetes for container orchestration, providing:

- Scalability through replica management
- High availability with multi-pod deployments
- Resource allocation and limits
- Health monitoring and self-healing
- Service discovery and load balancing

For detailed deployment instructions, see [K8S.md](K8S.md).

## Key Components

<details>
<summary>Frontend, backend, data and observability components, one by one</summary>

### Frontend Layer

1. **Dashboard (Next.js)**
   - Main user interface built with React and Next.js
   - Implements Atomic Design principles
   - Uses TailwindCSS with Neobrutalism design
   - Protected routes with authentication

2. **Auth Frontend (Vite)**
   - Handles user login and registration
   - Secure token storage and management
   - Responsive design with Tailwind CSS

3. **Landing Page (Astro)**
   - Marketing and product information
   - Fast, static site generation
   - Optimized for performance and SEO

### Backend Services

1. **API Gateway & Auth (NestJS)**
   - Authentication and authorization with OAuth2/JWT
   - RBAC (Role-Based Access Control)
   - API security and rate limiting
   - Service discovery and load balancing

2. **AI/ML Service (Python/FastAPI)**
   - Demand forecasting models
   - Time series analysis
   - Stock level optimization
   - Model training and validation

3. **Notification Service (Bun/TypeScript)**
   - Event-driven architecture with RabbitMQ
   - Multi-channel notifications (Email, Push, WebSocket, In-App)
   - Template management with Handlebars
   - Real-time WebSocket notifications
   - Device token management for push notifications
   - Graceful degradation when external providers unavailable

### Data Layer

1. **PostgreSQL** - Primary database for orders and inventory
2. **Redis** - Caching layer and session management
3. **Elasticsearch** - Analytics and search capabilities

### Observability Stack

1. **ELK Stack** - Centralized logging and monitoring
2. **Prometheus & Grafana** - Metrics collection and visualization

</details>

## Entity Relationships

Synkro uses a well-structured database schema with relationships between:

- Users and authentication
- Inventory management
- Order processing
- ML predictions
- Customer information

For a detailed entity relationship diagram, see the [ARCHITECTURE.md](ARCHITECTURE.md) document.

## Contributing

We welcome contributions to Synkro! Please see our contributing guidelines for more information.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Additional Documentation

- [Architecture Documentation](ARCHITECTURE.md) - Detailed system architecture
- [Kubernetes Guide](K8S.md) - Kubernetes deployment instructions
- [Brand](docs/brand.md) - Mark, hero and palette
