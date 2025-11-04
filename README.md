# Hotel Booking System - Microservices Architecture

A comprehensive hotel booking platform built with microservices architecture in Go, featuring distributed tracing, monitoring, event-driven notifications, and a Telegram bot interface.


## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Microservices](#microservices)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [API Documentation](#api-documentation)
- [Development](#development)
- [Monitoring & Observability](#monitoring--observability)
- [Testing](#testing)
- [Project Structure](#project-structure)

## Overview

This project is a hotel booking system demonstrating modern microservices architecture patterns in Go. The system supports two user roles (customers and hoteliers) with comprehensive booking management capabilities accessible through both REST APIs and a Telegram bot interface.

### Key Features

- **Multi-tenant Architecture**: Separate roles for customers and hoteliers
- **Distributed Tracing**: Jaeger integration for request tracing across services
- **Metrics Collection**: Prometheus metrics exposed by all services
- **Event-Driven Notifications**: Kafka-based asynchronous notification system
- **Authentication & Authorization**: Keycloak-based OAuth2/OIDC implementation
- **Service Communication**: REST APIs for external communication, gRPC for inter-service calls
- **Containerized Deployment**: Full Docker Compose orchestration
- **Telegram Bot Interface**: User-friendly conversational interface

## Architecture

The system follows a microservices architecture pattern with the following components:

![Architecture Diagram](https://github.com/Sinord/final-project/raw/master/components-diagram.png)

## Technology Stack

### Core Technologies

- **Language**: Go 1.23.1
- **API Framework**: 
  - REST: go-swagger (OpenAPI 2.0)
  - gRPC: Protocol Buffers v3
- **Database**: PostgreSQL 16.4
- **Authentication**: Keycloak (OAuth2/OIDC)
- **Message Queue**: Apache Kafka 7.3.0 with Zookeeper
- **Containerization**: Docker & Docker Compose

### Observability & Monitoring

- **Distributed Tracing**: Jaeger
- **Metrics**: Prometheus
- **Logging**: Structured logging across all services

### Libraries & Frameworks

- **Database Driver**: jackc/pgx/v5
- **Keycloak Client**: Nerzal/gocloak/v13
- **Kafka Client**: segmentio/kafka-go
- **Telegram Bot**: go-telegram-bot-api/v5
- **OpenTelemetry**: OTEL SDK for tracing
- **Configuration**: godotenv for environment management

## Microservices

### 1. Auth Service (`:8800`)

**Responsibility**: User authentication and authorization

**Features**:
- User registration with role assignment (customer/hotelier)
- Login with JWT token generation
- Password change functionality
- Keycloak integration for identity management
- Token validation for protected endpoints

**API Endpoints**:
- `POST /login` - User authentication
- `POST /register` - New user registration
- `POST /change-password` - Password modification
- `GET /metrics` - Prometheus metrics

**Database**: `auth_db` (Keycloak's database)

### 2. Hotel Service (REST: `:8888`, gRPC: `:50051`)

**Responsibility**: Hotel management and information retrieval

**Features**:
- CRUD operations for hotels
- Search hotels by city, name, or class (1-5 stars)
- Role-based access control (hoteliers can manage their hotels)
- Dual API exposure (REST and gRPC)
- gRPC service for internal service-to-service communication

**API Endpoints**:
- `GET /hotel` - Search hotels with filters
- `POST /hotel` - Create new hotel (hoteliers only)
- `GET /hotel/{hotel_id}` - Get hotel details
- `PUT /hotel/{hotel_id}` - Update hotel (owner only)
- `GET /metrics` - Prometheus metrics

**gRPC Service**:
- `GetHotel(HotelRequest)` - Retrieve hotel information

**Database**: `hotel_db`
```sql
hotels (id, name, city, address, hotel_class, cost, user_id)
```

### 3. Booking Service (`:8880`)

**Responsibility**: Booking management and lifecycle

**Features**:
- Create bookings with date validation
- Booking status management (Waiting, Confirmed, Canceled)
- Retrieve bookings by ID or hotel
- Calculate total cost based on hotel rate and duration
- gRPC client to fetch hotel information
- Role-based access (customers book, hoteliers manage)

**API Endpoints**:
- `POST /booking` - Create new booking (customers)
- `GET /booking` - Get bookings by hotel (hoteliers)
- `GET /booking/{booking_id}` - Get booking details
- `PUT /booking/{booking_id}` - Update booking status
- `GET /metrics` - Prometheus metrics

**Database**: `booking_db`
```sql
bookings (id, date_from, date_to, hotel_id, full_cost, status, user_id)
```

### 4. Notification Service

**Responsibility**: Asynchronous notification handling

**Features**:
- Kafka consumer for notification events
- Telegram notification integration
- Graceful shutdown handling
- Extensible handler architecture

**Kafka Integration**:
- Topic: Configurable via environment
- Group ID: notification-service
- Message handlers for different notification types

### 5. Telegram Bot

**Responsibility**: Conversational interface for the platform

**Features**:
- Multi-stage conversation flows
- User authentication through the bot
- Hotel search and creation
- Booking management
- Role-specific menu options
- Session management per user

**Supported Commands**:
- `/start` - Initialize bot interaction
- Interactive menus for:
  - Login/Register
  - Hotel operations (view, create, search)
  - Booking operations (create, view by ID, view by hotel)
  - Logout

**User Flows**:
1. **Authentication**: Login or register with role selection
2. **Hotel Management** (Hoteliers): Create hotels, view all hotels, get hotel by ID
3. **Booking Management**:
   - Customers: Create bookings, view booking by ID
   - Hoteliers: View all bookings for their hotels

## Prerequisites

Before running the project, ensure you have the following installed:

- **Docker**: Version 20.10 or higher
- **Docker Compose**: Version 2.0 or higher (or `docker-compose` v1.29+)
- **Make** (optional): For using Makefile commands
- **Go 1.23.1+** (for local development)
- **Protocol Buffers Compiler** (for gRPC code generation)
- **go-swagger** (for API code generation)

## Quick Start

### 1. Clone the Repository

```bash
git clone <repository-url>
cd go_hsse_hotels
```

### 2. Configure Environment Variables

Create a `.env` file in the project root based on `.env-example`:

```bash
# Example .env configuration
# PostgreSQL
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_PORT=5432
POSTGRES_DB=postgres

# Database Names
HOTEL_DB_NAME=hotel_db
BOOKING_DB_NAME=booking_db
AUTH_DB_NAME=auth_db

# Service Ports
HOTEL_REST_PORT=8888
HOTEL_GRPC_PORT=50051
BOOKING_REST_PORT=8880
AUTH_REST_PORT=8800

# Keycloak
KEYCLOAK_PORT=8080
KEYCLOAK_INNER_PORT=8080
KEYCLOAK_CLIENT=hotels-client
KEYCLOAK_REALM=hotels-realm
KEYCLOAK_CLIENT_SECRET=your-secret
KEYCLOAK_ADMIN=admin
KEYCLOAK_ADMIN_PASSWORD=admin

# Kafka
KAFKA_PORT=9092
ZOOKEEPER_PORT=2181

# Jaeger
JAEGER_AGENT_PORT=6831
JAEGER_SEND_PORT=14268

# Prometheus
PROMETHEUS_PORT=9090

# Telegram
TELEGRAM_API_KEY=your-telegram-bot-token
```

### 3. Build and Run

Using Make:
```bash
make build
```

Or using Docker Compose directly:
```bash
docker compose up -d --build
```

### 4. Verify Services

Check that all containers are running:
```bash
docker compose ps
```

View logs for a specific service:
```bash
docker compose logs <service-name>
# Example: docker compose logs hotel
```

### 5. Access Services

- **Hotel API**: http://localhost:8888
- **Booking API**: http://localhost:8880
- **Auth API**: http://localhost:8800
- **Keycloak Admin**: http://localhost:8080
- **Jaeger UI**: http://localhost:16686
- **Prometheus**: http://localhost:9090

## Configuration

### Database Initialization

The system automatically creates three separate databases on startup:
- `hotel_db` - Hotel service data
- `booking_db` - Booking service data
- `auth_db` - Keycloak authentication data

Database schemas are initialized via SQL scripts in `scripts/init_sql/`:
- `init_hotel.sql` - Hotels table
- `init_booking.sql` - Bookings table
- `init_telegram.sql` - Telegram bot user data

### Keycloak Setup

Keycloak is pre-configured with a realm export (`keycloak/config/realm-export.json`). The configuration includes:
- Realm: `hotels-realm`
- Client: `hotels-client`
- Roles: `customer`, `hotelier`

### Service Communication

- **External → Services**: REST APIs (Swagger/OpenAPI)
- **Booking → Hotel**: gRPC (for hotel information retrieval)
- **Services → Keycloak**: REST API for token validation
- **Services → Jaeger**: OTLP for trace export
- **Services → Kafka**: For event publishing/consumption

## API Documentation

API specifications are defined using OpenAPI 2.0 (Swagger):

- **[Auth API Specification](/auth/api/swagger/auth.yaml)**
- **[Hotel API Specification](/hotel/api/swagger/hotel.yaml)**
- **[Booking API Specification](/booking/api/swagger/booking.yaml)**

### Authentication

Most endpoints require authentication. Include the token in the `api_key` header:

```bash
curl -H "api_key: YOUR_JWT_TOKEN" http://localhost:8888/hotel
```

### Example API Usage

#### Register a New User

```bash
curl -X POST http://localhost:8800/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "login": "testuser",
    "password": "password123",
    "role": "customer",
    "telegram_id": 123456789
  }'
```

#### Login

```bash
curl -X POST http://localhost:8800/login \
  -H "Content-Type: application/json" \
  -d '{
    "login": "testuser",
    "password": "password123"
  }'
```

#### Create a Hotel (Hotelier)

```bash
curl -X POST http://localhost:8888/hotel \
  -H "Content-Type: application/json" \
  -H "api_key: YOUR_TOKEN" \
  -d '{
    "name": "Grand Hotel",
    "city": "Moscow",
    "address": "Red Square 1",
    "hotel_class": 5,
    "cost": 15000
  }'
```

#### Search Hotels

```bash
curl "http://localhost:8888/hotel?city=Moscow&hotel_class=5"
```

#### Create a Booking (Customer)

```bash
curl -X POST http://localhost:8880/booking \
  -H "Content-Type: application/json" \
  -H "api_key: YOUR_TOKEN" \
  -d '{
    "hotel_id": 1,
    "date_from": "01-12-2024",
    "date_to": "05-12-2024"
  }'
```

## Development

### Code Generation

The project uses code generation from OpenAPI specs and Protocol Buffers:

#### Generate All Code

```bash
make codegen
```

#### Generate from Swagger/OpenAPI

```bash
make swagger_generate
# Or manually:
./scripts/generate_from_swagger.sh
```

This generates:
- Server boilerplate
- Request/response models
- Validation logic
- API handlers structure

#### Generate gRPC Code

```bash
make grpc_generate
```

This generates Go code from `.proto` files for:
- Hotel service gRPC server
- Booking service gRPC client

### Local Development Setup

1. **Install Dependencies**:
```bash
# For each service
cd hotel && go mod download
cd ../booking && go mod download
cd ../auth && go mod download
```

2. **Run Services Locally**:
```bash
# Set environment variables
source .env

# Run a service
cd hotel && go run cmd/main.go
```

3. **Run with Hot Reload** (using air or similar):
```bash
air -c .air.toml
```

### Project Structure

```
go_hsse_hotels/
├── api/proto/                  # Protocol Buffer definitions
├── auth/                       # Auth microservice
│   ├── cmd/                    # Service entry point
│   ├── internal/
│   │   ├── impl/              # Business logic implementations
│   │   ├── models/            # Data models
│   │   └── restapi/           # Generated API code
│   └── api/swagger/           # OpenAPI specification
├── booking/                    # Booking microservice
│   ├── cmd/
│   ├── internal/
│   │   ├── database_service/  # Database operations
│   │   ├── grpc/              # gRPC client & generated code
│   │   ├── models/
│   │   └── restapi/
│   └── api/swagger/
├── hotel/                      # Hotel microservice
│   ├── cmd/
│   │   ├── grpc/              # gRPC server startup
│   │   └── rest/              # REST server startup
│   ├── internal/
│   │   ├── database_service/
│   │   ├── grpc/              # gRPC server & generated code
│   │   ├── models/
│   │   └── restapi/
│   └── api/swagger/
├── notification/               # Notification microservice
│   ├── cmd/
│   └── internal/
│       ├── handlers/          # Message handlers
│       ├── server/            # Kafka consumer
│       └── services/          # Notification logic
├── telegram_bot/               # Telegram bot interface
│   ├── cmd/
│   ├── api_service/           # API client for services
│   ├── database_service/      # Bot's database operations
│   ├── stages/                # Conversation flow stages
│   └── user_info/             # User session management
├── pkg/                        # Shared packages
│   ├── client/                # Keycloak client
│   ├── config/                # Shared configuration
│   ├── jaeger/                # Tracing setup
│   ├── middlewares/           # Prometheus metrics middleware
│   └── notification/          # Kafka notification client
├── keycloak/config/           # Keycloak realm configuration
├── scripts/
│   ├── init_sql/              # Database initialization scripts
│   └── generate_from_swagger.sh
├── docker-compose.yaml        # Service orchestration
├── Makefile                   # Build automation
└── prometheus.yml             # Prometheus configuration
```

## Monitoring & Observability

### Prometheus Metrics

All services expose metrics at `/metrics` endpoint:

- **Request count**: HTTP request totals
- **Request duration**: Latency histograms
- **Error count**: Failed request totals
- **Custom business metrics**: Service-specific metrics

Access Prometheus: http://localhost:9090

**Example Queries**:
```promql
# Request rate for hotel service
rate(http_requests_total{job="hotel"}[5m])

# 95th percentile latency
histogram_quantile(0.95, http_request_duration_seconds_bucket)

# Error rate
rate(http_requests_errors_total[5m])
```

### Distributed Tracing with Jaeger

All services are instrumented with OpenTelemetry:

Access Jaeger UI: http://localhost:16686

**Trace Features**:
- Request flow across services
- Service dependencies
- Latency breakdown
- Error tracking

### Logging

Services use structured logging with contextual information:
- Request ID
- User ID
- Service name
- Trace ID (for correlation with Jaeger)

View logs:
```bash
docker compose logs -f <service-name>
```

## Testing

### Run Unit Tests

```bash
# Test a specific service
cd hotel && go test ./...

# Test with coverage
go test -cover ./...

# Test with race detection
go test -race ./...
```

### Run Integration Tests

```bash
# Hotel service integration tests
cd hotel && go test -tags=integration ./test/...
```

### Load Testing

Use tools like `hey`, `wrk`, or `k6`:

```bash
# Example with hey
hey -n 10000 -c 100 http://localhost:8888/hotel
```

## Makefile Commands

```bash
make build          # Stop, rebuild, and start all services
make up             # Start all services (rebuild if needed)
make down           # Stop and remove all containers
make update         # Pull latest code and rebuild
make ps             # Show container status
make codegen        # Generate code from Swagger and Protobuf
make swagger_generate  # Generate API code from OpenAPI specs
make grpc_generate  # Generate gRPC code from .proto files
make pull           # Pull latest changes from git
```

## Docker Services

| Service | Container Name | Internal Port | External Port | Purpose |
|---------|---------------|---------------|---------------|---------|
| PostgreSQL | db | 5432 | 5432 | Multi-database persistence |
| Hotel | hotel-svc | 8888, 50051 | 8888, 50051 | Hotel management |
| Booking | booking-svc | 8880 | 8880 | Booking management |
| Auth | auth-svc | 8800 | 8800 | Authentication |
| Notification | notification-svc | - | - | Notification handling |
| Telegram Bot | telegram | - | - | Bot interface |
| Keycloak | keycloak | 8080 | 8080 | Identity management |
| Kafka | kafka | 9092 | 9092 | Message broker |
| Zookeeper | zookeeper | 2181 | 2181 | Kafka coordination |
| Jaeger | jaeger | 16686, 14268 | 16686, 14268 | Distributed tracing |
| Prometheus | prometheus | 9090 | 9090 | Metrics collection |

## Security Considerations

- **Authentication**: OAuth2/OIDC via Keycloak
- **Authorization**: Role-based access control (RBAC)
- **Token Validation**: Every protected endpoint validates JWT tokens
- **Database Security**: Connection pooling with pgx driver
- **Secret Management**: Environment variables (use secret managers in production)
- **Network Isolation**: Services communicate via Docker network

## Production Considerations

Before deploying to production:

1. **Configuration Management**: Use proper secret managers (Vault, AWS Secrets Manager)
2. **Database**: 
   - Set up replication and backups
   - Use connection pooling
   - Implement migration strategy
3. **Monitoring**:
   - Set up alerting rules in Prometheus
   - Configure log aggregation (ELK, Loki)
   - Set up uptime monitoring
4. **Scaling**:
   - Configure horizontal pod autoscaling
   - Use load balancers
   - Implement rate limiting
5. **Security**:
   - Enable TLS/SSL for all services
   - Implement API gateway
   - Regular security audits
6. **Performance**:
   - Add caching layer (Redis)
   - Optimize database queries
   - Implement circuit breakers
