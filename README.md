# ParkGrid — Smart Urban Mobility & Automated Parking Slot Allocation Platform

ParkGrid is a Spring Boot microservices-based smart parking management platform designed to automate parking slot allocation, vehicle reservations, occupancy management, and billing across multiple parking facilities. It provides real-time parking availability, secure role-based access, automated booking workflows, and centralized administration.

The platform follows a distributed microservices architecture using Spring Boot, Spring Cloud Netflix Eureka, Spring Cloud API Gateway, OpenFeign inter-service communication, JWT authentication, PostgreSQL, Docker, and a React + Vite frontend.

## System Architecture
```mermaid
flowchart TB
    U["React Frontend / Postman"]
    GW["API Gateway<br/>Port 8080"]
    EU["Eureka Server<br/>Port 8761"]

    AUTH["Auth Service<br/>Port 8081"]
    BOOK["Booking Service<br/>Port 8082"]
    RECORD["Record Service<br/>Port 8083"]
    BILL["Billing Service<br/>Port 8084"]
    CENTER["Service Center Service<br/>Port 8085"]

    AUTHDB[("auth_db")]
    BOOKDB[("booking_db")]
    RECORDDB[("record_db")]
    CENTERDB[("service_center_db")]

    U -->|"HTTP :8080"| GW

    GW -->|"lb://AUTH-SERVICE"| AUTH
    GW -->|"lb://BOOKING-SERVICE"| BOOK
    GW -->|"lb://RECORD-SERVICE"| RECORD
    GW -->|"lb://BILLING-SERVICE"| BILL
    GW -->|"lb://SERVICE-CENTER-SERVICE"| CENTER

    EU -.->|"Service Discovery"| GW
    EU -.->|"Registration / Discovery"| AUTH
    EU -.-> BOOK
    EU -.-> RECORD
    EU -.-> BILL
    EU -.-> CENTER

    AUTH --> AUTHDB
    BOOK --> BOOKDB
    RECORD --> RECORDDB
    CENTER --> CENTERDB

    BOOK -->|"Feign + Bearer JWT"| CENTER
    BOOK -->|"Feign + Bearer JWT"| RECORD
    RECORD -->|"Feign + Bearer JWT"| BILL

    classDef gateway fill:#2563eb,color:#fff,stroke:#1d4ed8
    classDef registry fill:#7c3aed,color:#fff,stroke:#6d28d9
    classDef service fill:#334155,color:#fff,stroke:#64748b
    classDef database fill:#475569,color:#fff,stroke:#94a3b8

    class GW gateway
    class EU registry
    class AUTH,BOOK,RECORD,BILL,CENTER service
    class AUTHDB,BOOKDB,RECORDDB,CENTERDB database
```


### Microservices & Technology Stack

| Module | Port | Responsibility |
|---|---:|---|
| eureka-server | 8761 | Netflix Eureka service registry and service discovery |
| api-gateway | 8080 | Centralized API routing, service discovery, and request forwarding |
| auth-service | — | User registration, login, JWT generation, password encryption, and authentication |
| parking-service | — | Parking location management, parking slot creation, and slot availability |
| booking-service | — | Parking reservations, booking management, and slot allocation |
| billing-service | — | Parking charges, billing management, and payment status |
| admin-service | — | Administrative operations and parking facility management |
| client-service | — | Client-facing operations and user-specific data access |

**Backend:** Java, Spring Boot 4, Spring Cloud, Spring Security, Spring Data JPA, PostgreSQL, JWT, OpenFeign, Maven.

**Frontend:** React, Vite, JavaScript, Axios, React Router, CSS.

**Infrastructure:** Docker, Dockerfiles for individual microservices, Render cloud deployment.

## Core Features

### Authentication & Authorization

- User registration and login through auth-service.
- Secure password hashing using BCrypt.
- Stateless authentication using JSON Web Tokens (JWT).
- Role-Based Access Control (RBAC) with ADMIN and USER roles.
- JWT authentication and authorization across protected microservices.
- Protected API endpoints based on user permissions.

### Smart Parking Management

- Create and manage multiple parking locations.
- Automatically generate parking slots based on configured capacity.
- Retrieve parking locations and available parking information.
- Manage parking slot occupancy.
- Support centralized parking facility administration.

### Booking & Slot Allocation Workflow

1. Customer authenticates through auth-service and receives a JWT.
2. Customer views available parking locations and slots.
3. Customer submits a parking reservation with the required booking details.
4. booking-service validates the reservation details.
5. booking-service communicates with parking-service using OpenFeign.
6. Parking availability is checked before confirming the reservation.
7. Booking information is persisted in the database.
8. Billing-service handles the associated parking charges.

### Billing & Payment Management

- Generate parking billing information associated with bookings.
- Retrieve customer-specific billing information.
- Track payment status.
- Support billing operations through dedicated REST APIs.
- Maintain communication between booking-service and billing-service.

### Administrative Management

- Dedicated admin-service for administrative operations.
- Admin-controlled parking location management.
- Manage parking capacity and slot configurations.
- Role-based access to administrative endpoints.
- Support centralized management of parking facilities.

## Inter-Service Communication

ParkGrid follows a distributed microservices architecture.

- **Eureka Server:** Maintains the service registry and enables service discovery.
- **API Gateway:** Provides a single entry point for frontend and external API requests.
- **OpenFeign:** Enables declarative REST communication between microservices.
- **JWT Security:** Each protected microservice validates authentication tokens.
- **PostgreSQL:** Provides persistent relational storage for application data.

## Key API Endpoints

Base URL: `http://localhost:8080`

**Authentication**
- POST `/api/auth/register` — Register a new user.
- POST `/api/auth/login` — Authenticate and generate JWT.

**Parking Management**
- GET `/api/parking` — Retrieve parking locations.
- POST `/api/parking` — Create parking locations.
- GET `/api/parking/{id}` — Retrieve parking location details.

**Booking Management**
- POST `/api/bookings` — Create a parking reservation.
- GET `/api/bookings` — Retrieve booking information.
- GET `/api/bookings/{id}` — Retrieve a specific booking.

**Billing**
- GET `/api/billing` — Retrieve billing information.
- GET `/api/billing/user/{id}` — Retrieve user-specific billing information.

**Client Operations**
- GET `/api/client/billing/user/{id}` — Retrieve client billing information.

**Note:** Additional administrative, slot management, payment, and service-specific endpoints are available through their respective microservices.

## Running the Project

### Prerequisites

- Java Development Kit (JDK)
- Maven
- PostgreSQL
- Node.js and npm
- Docker Desktop
- Postman

### Backend Setup

1. Clone the repository.

```bash
git clone https://github.com/pradeepyaswanth/ParkGrid-Fullstack.git
```

2. Navigate to the backend directory.

```bash
cd ParkGrid-Fullstack/Backend
```

3. Configure PostgreSQL database connections in the respective microservice `application.properties` files.

4. Start the services in the following order:

```text
1. eureka-server
2. auth-service
3. parking-service
4. billing-service
5. booking-service
6. admin-service
7. client-service
8. api-gateway
```

5. Access Eureka Service Discovery:

```text
http://localhost:8761
```

6. Access the API Gateway:

```text
http://localhost:8080
```

### Frontend Setup

```bash
cd Frontend
npm install
npm run dev
```

The Vite development server starts the React frontend.

## Docker Deployment

Each backend microservice contains its own Dockerfile for independent containerization.

Build an individual service:

```bash
docker build -t parkgrid-auth ./Backend/auth-service
```

Run a Docker container:

```bash
docker run -p 8081:8081 parkgrid-auth
```

Repeat the process for the remaining microservices, configuring their respective environment variables and service connections.

## Cloud Deployment

**Render Deployment**

ParkGrid microservices are configured for independent Docker-based deployment on Render.

Deployment architecture:

- Each microservice is deployed as an individual Docker service.
- Each service uses its own Dockerfile.
- Eureka Server provides service discovery.
- API Gateway acts as the centralized entry point.
- Database connectivity is configured through service environment variables.

**Note:** Database-dependent services require valid PostgreSQL configuration to start successfully. A deployment without database connectivity does not provide fully functional persistence-dependent workflows.

## Project Objectives

- Implement a scalable microservices architecture.
- Automate parking slot allocation and reservation management.
- Prevent conflicting parking reservations.
- Provide secure authentication and role-based authorization.
- Enable independent deployment and maintenance of services.
- Centralize parking facility administration.
- Improve parking utilization and urban mobility management.

## Repository

GitHub: https://github.com/pradeepyaswanth/ParkGrid-Fullstack

**Project:** ParkGrid — Smart Urban Mobility & Automated Parking Slot Allocation Platform

**Architecture:** Spring Boot Microservices + React Frontend

**Domain:** Smart Mobility | Parking Automation | Distributed Systems
