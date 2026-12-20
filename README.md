# SmartClinix

SmartClinix is a microservices-based clinic management system built with **Go (Gin + GORM)**, **Next.js (TypeScript + Tailwind CSS)**, **PostgreSQL**, **RabbitMQ**, and an observability stack powered by **Prometheus**, **Grafana**, and **cAdvisor**.

It manages clinic authentication, patient records, appointment scheduling, and medical records with an event-driven architecture.

---

## System Architecture

```mermaid
flowchart LR
    FE["Frontend<br/>Next.js (:3000)"]

    AUTH["Auth Service<br/>Go / Gin (:8082)"]
    PAT["Patient Service<br/>Go / Gin (:8080)"]
    APPT["Appointment Service<br/>Go / Gin (:8083)"]
    MED["Medical Records Service<br/>Go / Gin (:8081)"]

    DB_AUTH[("auth-db<br/>PostgreSQL (:5433)")]
    DB_PAT[("patient-db<br/>PostgreSQL (:5434)")]
    DB_APPT[("appointment-db<br/>PostgreSQL (:5436)")]
    DB_MED[("medical-records-db<br/>PostgreSQL (:5435)")]

    RMQ["RabbitMQ<br/>Queue: medical_record_needed<br/>(:5672 / UI :15672)"]

    PROM["Prometheus (:9090)"]
    GRAF["Grafana (:3001)"]
    CADV["cAdvisor (:8088)"]

    FE --> AUTH
    FE --> PAT
    FE --> APPT
    FE --> MED

    AUTH --> DB_AUTH
    PAT --> DB_PAT
    APPT --> DB_APPT
    MED --> DB_MED

    APPT -- "HTTP: Validate Patient" --> PAT
    APPT -- "Publish Event" --> RMQ
    RMQ -- "Consume Event" --> MED

    PROM --> RMQ
    PROM --> CADV
    GRAF --> PROM
```

### Architectural Highlights
- **Microservices with Database-per-Service**: Each backend service (`auth`, `patient`, `appointment`, `medical_records`) is a standalone Go module with its own Dockerfile and dedicated PostgreSQL 15 instance.
- **Inter-Service Communication**:
  - **Synchronous (HTTP)**: `appointment-service` calls `patient-service` to validate `patient_id` when creating appointments and exposes a `/patients` proxy route.
  - **Asynchronous (RabbitMQ)**: Creating an appointment publishes a persistent `medical_record_needed` event to RabbitMQ. `medical-records-service` consumes this queue (with automatic reconnect and idempotency checks by `appointment_id`) and automatically creates a pending medical record.
- **Business Rules**: `appointment-service` enforces a 24-hour lock window—appointments cannot be modified if less than 24 hours remain before the scheduled date and time.
- **Observability**: Prometheus scrapes metrics from RabbitMQ (`rabbitmq_prometheus` plugin) and cAdvisor, visualized through a pre-provisioned Grafana dashboard (`MDD Service Overview`).

---

## Project Structure

```text
SmartClinix/
├── backend/
│   ├── docker-compose.yml            # Full stack: 4 Go services, 4 Postgres DBs, RabbitMQ, Prometheus, Grafana, cAdvisor
│   ├── go.mod                        # Backend root Go module definition
│   ├── SECURITY.md                   # Database & credential security guidelines (Thai)
│   ├── testing/
│   │   └── api-test.http             # VS Code REST Client API test suite
│   └── internal/
│       ├── auth/                     # Authentication & user management service (:8082)
│       │   ├── config/               # Env-based DB, server, and JWT config
│       │   ├── database/             # PostgreSQL connection & pooling
│       │   ├── handler/              # Register, Login, Me, ListDoctors HTTP handlers
│       │   ├── middleware/           # JWT Bearer authentication middleware
│       │   ├── model/                # User model (doctor, pharmacist, admin)
│       │   ├── repository/           # GORM queries & JWT generation
│       │   ├── Dockerfile
│       │   └── main.go
│       ├── patient/                  # Patient management service (:8080)
│       │   ├── config/
│       │   ├── database/
│       │   ├── handler/              # Patient CRUD handlers
│       │   ├── model/                # Patient model (including text[] histories)
│       │   ├── repository/
│       │   ├── Dockerfile
│       │   └── main.go
│       ├── appointment/              # Appointment scheduling service (:8083)
│       │   ├── client/               # HTTP client for patient-service
│       │   ├── config/
│       │   ├── database/
│       │   ├── handler/              # Appointment CRUD & 24h edit validation
│       │   ├── messaging/            # RabbitMQ publisher (medical_record_needed)
│       │   ├── model/                # Appointment model
│       │   ├── repository/
│       │   ├── Dockerfile
│       │   └── main.go
│       └── medical_records/          # Medical records service (:8081)
│           ├── config/
│           ├── database/
│           ├── handler/              # MedicalRecord CRUD handlers
│           ├── messaging/            # RabbitMQ consumer (auto-creates pending records)
│           ├── model/                # MedicalRecord model
│           ├── repository/
│           ├── Dockerfile
│           └── main.go
├── frontend/                         # Next.js web application (:3000)
│   ├── app/
│   │   ├── (auth)/                   # Unauthenticated routes
│   │   │   ├── login/page.tsx        # Login page
│   │   │   └── register/page.tsx     # Registration page
│   │   ├── (main)/                   # Auth-guarded dashboard routes
│   │   │   ├── layout.tsx            # JWT auth guard & sidebar layout
│   │   │   ├── page.tsx              # Clinic dashboard overview & calendar
│   │   │   ├── patients/page.tsx     # Patient directory, search & registration
│   │   │   ├── appointments/page.tsx # Appointment scheduling & status management
│   │   │   └── medical-records/page.tsx # Medical records listing, creation & editing
│   │   ├── globals.css
│   │   └── layout.tsx
│   ├── components/
│   │   ├── feature/                  # Domain dialogs (AppointRegist, PateintRegist)
│   │   ├── layout/                   # Header, Sidebar
│   │   └── ui/                       # Reusable UI primitives (button, calendar, dialog, Statcard)
│   ├── lib/
│   │   ├── api.ts                    # Typed REST API client & JWT token helpers
│   │   └── utils.ts
│   └── package.json
└── monitoring/
    ├── prometheus/
    │   └── prometheus.yml            # Scrape configs for Prometheus, cAdvisor, RabbitMQ
    └── grafana/
        ├── dashboards/
        │   └── overview.json         # Pre-configured "MDD Service Overview" dashboard
        └── provisioning/
            ├── dashboards/dashboard.yml
            └── datasources/prometheus.yml
```

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4, Radix UI / shadcn, Lucide Icons, `react-day-picker`, `date-fns` |
| **Backend** | Go 1.25, Gin, GORM, `golang-jwt/jwt/v5`, `bcrypt`, `godotenv`, `amqp091-go`, `lib/pq` |
| **Databases** | PostgreSQL 15 (`postgres:15-alpine`) — isolated instance per microservice |
| **Messaging** | RabbitMQ 3 (`rabbitmq:3-management`) with `rabbitmq_prometheus` plugin |
| **Monitoring** | Prometheus v3.5.0, Grafana 12.2.0, cAdvisor v0.52.1 |
| **Containerization** | Docker & Docker Compose (multi-stage Alpine builds for Go services) |

---

## Services & Ports

| Service | Container / Target | Host Port | Purpose |
| --- | --- | --- | --- |
| **Frontend** | Local Next.js dev/prod | `3000` | Web dashboard UI |
| **Patient Service** | `patient-service` | `8080` | Patient CRUD API |
| **Medical Records Service** | `medical-records-service` | `8081` | Medical records CRUD API + RabbitMQ consumer |
| **Auth Service** | `auth-service` | `8082` | Registration, JWT login, user profile, doctor list |
| **Appointment Service** | `appointment-service` | `8083` | Appointment CRUD API + RabbitMQ publisher |
| **Auth DB** | `auth-db` | `5433` | PostgreSQL (`auth_db`) |
| **Patient DB** | `patient-db` | `5434` | PostgreSQL (`patient_db`) |
| **Medical Records DB** | `medical-records-db` | `5435` | PostgreSQL (`medical_records_db`) |
| **Appointment DB** | `appointment-db` | `5436` | PostgreSQL (`appointment_db`) |
| **RabbitMQ** | `rabbitmq` | `5672` / `15672` / `15692` | AMQP / Management UI / Prometheus metrics |
| **Prometheus** | `prometheus` | `9090` | Metrics collection & querying |
| **Grafana** | `grafana` | `3001` | Dashboards (`admin` / `admin`) |
| **cAdvisor** | `cadvisor` | `8088` | Container CPU & memory metrics |

---

## API Overview

### Auth Service (`http://localhost:8082`)
| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/auth/register` | Public | Register a user (`username`, `password`, `role`: `doctor` \| `pharmacist` \| `admin`) |
| `POST` | `/auth/login` | Public | Authenticate user and return JWT token |
| `GET` | `/auth/me` | Bearer JWT | Get current authenticated user profile |
| `GET` | `/auth/doctors` | Public | List all registered users with role `doctor` |

### Patient Service (`http://localhost:8080`)
| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/patients` | Create a new patient (unique `personal_id`) |
| `GET` | `/patients` | List all patients |
| `GET` | `/patients/:id` | Get patient details by ID |
| `PUT` | `/patients/:id` | Update patient information |
| `DELETE` | `/patients/:id` | Delete a patient |

### Appointment Service (`http://localhost:8083`)
| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/appointments` | Create an appointment (validates `patient_id` and publishes RabbitMQ event) |
| `GET` | `/appointments` | List all appointments |
| `PUT` | `/appointments/:id` | Update appointment (blocked if `< 24` hours before appointment time) |
| `DELETE` | `/appointments/:id` | Delete an appointment |
| `GET` | `/patients` | Proxy endpoint returning patients from Patient Service |

### Medical Records Service (`http://localhost:8081`)
| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/medical-records` | Manually create a medical record |
| `GET` | `/medical-records` | List all medical records (includes records auto-created from appointments) |
| `GET` | `/medical-records/:id` | Get a medical record by ID |
| `PUT` | `/medical-records/:id` | Update diagnosis, treatment, and notes |
| `DELETE` | `/medical-records/:id` | Delete a medical record |

---

## Getting Started

### Prerequisites
- [Docker](https://www.docker.com/) & Docker Compose
- [Node.js](https://nodejs.org/) (v20+) and npm (for the frontend)
- [Go](https://go.dev/) 1.25+ (optional, only needed if running backend services outside Docker)

### 1. Start Backend, Databases, RabbitMQ & Monitoring
From the `backend/` directory:

```bash
cd backend
docker compose up --build -d
```

Verify that all containers are healthy:

```bash
docker compose ps
```

### 2. Start the Frontend
From the `frontend/` directory:

```bash
cd frontend
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.
- Register an account at `/register` (e.g., role `doctor`, `pharmacist`, or `admin`).
- Sign in at `/login` to access the clinic dashboard.

### 3. Running Individual Go Services Locally (Optional)
Each microservice reads environment variables (or `backend/.env` via `godotenv`). Common environment variables include:

```env
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=your_password
DB_NAME=your_db
DB_SSLMODE=disable
SERVER_PORT=8080
JWT_SECRET=your-secret-key          # auth-service
RABBITMQ_URL=amqp://guest:guest@localhost:5672/   # appointment & medical_records
PATIENT_SERVICE_URL=http://localhost:8080         # appointment-service
```

Run a service directly:

```bash
cd backend/internal/patient
go run main.go
```

---

## API Testing

A ready-to-use HTTP test suite is available in `backend/testing/api-test.http`.
Open it in VS Code with the **REST Client** extension to test all endpoints across Auth, Patient, Appointment, and Medical Records services, including verifying that creating an appointment automatically produces a medical record via RabbitMQ.

---

## Monitoring & Dashboards

Once Docker Compose is running:
- **Grafana**: [http://localhost:3001](http://localhost:3001) (Default credentials: `admin` / `admin`) — includes the pre-provisioned **MDD Service Overview** dashboard showing:
  - RabbitMQ Messages Ready & Unacked
  - Container CPU Usage (cores)
  - Container Memory Usage (MiB)
- **Prometheus**: [http://localhost:9090](http://localhost:9090)
- **RabbitMQ Management UI**: [http://localhost:15672](http://localhost:15672) (Default credentials: `guest` / `guest`)
- **cAdvisor**: [http://localhost:8088](http://localhost:8088)

---

## Security Notes

Database connection security practices are documented in `backend/SECURITY.md`:
- Credentials are configured via environment variables rather than hardcoded in source code.
- GORM prepared statements (`PrepareStmt: true`) are enabled to help prevent SQL injection.
- Database connection pools (`MaxIdleConns`, `MaxOpenConns`, `ConnMaxLifetime`) are configured on PostgreSQL connections.
- Passwords are hashed using `bcrypt` and sessions use signed JWT tokens.

> **Note for Production**: Default credentials in `backend/docker-compose.yml` (database passwords, `JWT_SECRET`, RabbitMQ `guest/guest`, Grafana `admin/admin`), `DB_SSLMODE=disable`, and permissive CORS (`AllowOrigins: ["*"]`) are intended for local development only. Replace secrets, restrict CORS origins, and enable TLS (`sslmode=require`) before deploying to production.

