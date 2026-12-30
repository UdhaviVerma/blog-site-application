# Blog Site Microservices Application (Spring Boot 3 + React 18)

Complete full-stack implementation of the **IIHT Blog Site Application Case Study**, engineered with **Domain-Driven Design (DDD)**, **CQRS + Event Sourcing**, **Single Data Store per Microservice (MySQL 8.4 + MongoDB)**, **Spring Cloud API Gateway**, **JWT Security + XSS/SQLi Protection**, **>80% JUnit 5 JaCoCo Coverage**, and a **SOLID React SPA**.

---

## 1. Microservice Architecture & Ports

| Component | Port | Data Store | Key Responsibilities |
| :--- | :---: | :--- | :--- |
| **React SPA (`frontend`)** | `4200` | Browser Storage | Home, Register (US_01), Login, Create/Edit Blog (US_02), My Blogs (US_03), Search by Category & Date Duration + Author Details (US_04), Comments & Likes |
| **API Gateway (`api-gateway`)** | `8080` | Stateless | Common REST Entrypoint, Token-Window Rate Limiting (`429`), Edge XSS/SQLi Filter, Unified CORS, Aggregated Swagger UI |
| **User Service (`user-service`)** | `8081` | **MySQL 8.4** (`blogsite_user_db`) | User Registration, BCrypt + JWT Issuance, Author Profile Lookup, Notifications, SQL Stored Procedures, SQL Triggers, 10,000-row Automated Backup |
| **Blog Command Service (`blog-command-service`)** | `8082` | **MongoDB** (`blogsite_command_db`) | CQRS Write Model, Immutable `blog_event_store` Event Sourcing, Ownership Enforcement, Likes/Comments, 10,000-row Backup |
| **Blog Query Service (`blog-query-service`)** | `8083` | **MongoDB** (`blogsite_query_db`) | CQRS Read Projections, `@Query` Regex Search, `MongoTemplate` Aggregations (`MatchOperation`, `GroupOperation`, `AggregationResults`), **Creational Builder & Factory Pattern** |

---

## 2. Quick Start (One-Click Run)

### Option A: PowerShell One-Click Script
```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\start-all.ps1
```
To stop all services:
```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\stop-all.ps1
```

### Option B: IntelliJ IDEA
1. Open `C:\Users\2317404\.gemini\antigravity\scratch\blog-site-application` in **IntelliJ IDEA**.
2. Pre-configured Run Configurations automatically appear in the top-right Run dropdown (`.run/*.run.xml`):
   - `1. User Service (8081 - MySQL)`
   - `2. Blog Command Service (8082 - CQRS Write)`
   - `3. Blog Query Service (8083 - CQRS Read)`
   - `4. API Gateway (8080 - Entrypoint)`
3. Run `npm run dev` inside `frontend/` to open `http://localhost:4200`.

### Option C: VS Code
1. Open `C:\Users\2317404\.gemini\antigravity\scratch\blog-site-application` in **VS Code**.
2. Press `Ctrl+Shift+P` -> **Tasks: Run Task** -> **Start Complete BlogSite Stack**.

---

## 3. Live Application URLs & Demo Credentials

- **Frontend Web App:** http://localhost:4200
- **API Gateway Base URL:** http://localhost:8080
- **Unified OpenAPI / Swagger UI:** http://localhost:8080/swagger-ui.html
- **Gateway Topology Status:** http://localhost:8080/api/gateway/status

### Pre-Seeded Demo Accounts
| Role | Username | Email | Password |
| :--- | :--- | :--- | :--- |
| **User / Author** | `Rushabh Mahant` | `rushabh.mahant@casestudy.com` | `Pass1234` |
| **User / Author** | `Ananya Sharma` | `ananya.sharma@casestudy.com` | `Pass1234` |
| **Administrator** | `BlogSiteAdmin` | `admin@blogsite.com` | `Admin1234` |

---

## 4. Exposed REST Endpoints (Via API Gateway `http://localhost:8080`)

| Method | Endpoint | Auth | Description |
| :---: | :--- | :---: | :--- |
| `POST` | `/api/v1.0/blogsite/user/register` | Public | Register a new user (`@` & `.com` email, ≥8 alphanumeric password) |
| `POST` | `/api/v1.0/blogsite/user/login` | Public | Authenticate user and receive Bearer JWT |
| `GET` | `/api/v1.0/blogsite/blogs/info/{category}` | Public | Fetch blogs matching category with author details |
| `GET` | `/api/v/1.0/blogsite/blogs/get/{category}/{durationFromRange}/{durationToRange}` | Public | Fetch blogs by category & date range (`YYYY-MM-DD`) composed via **Creational Builder Pattern** (also mapped at `/api/v1.0/...`) |
| `GET` | `/api/v1.0/blogsite/user/getall` | Bearer JWT | Fetch all blogs created by the logged-in user |
| `POST` | `/api/v1.0/blogsite/user/blogs/add/{blogname}` | Bearer JWT | Add new blog (Blog Name ≥ 20 chars, Category ≥ 20 chars, Article ≥ 1,000 words) |
| `PUT` | `/api/v1.0/blogsite/user/blogs/update/{id}` | Bearer JWT | Update an existing blog owned by the user |
| `DELETE` | `/api/v1.0/blogsite/user/delete/{blogname}` | Bearer JWT | Delete a blog created by the user |

---

## 5. Testing & Code Coverage (>80% JaCoCo)

- **Backend JUnit 5 + JaCoCo Reports:**
  ```powershell
  mvn clean test
  ```
  HTML reports are generated in `<module>/target/site/jacoco/index.html`.
- **Frontend Vitest + React Testing Library:**
  ```powershell
  cd frontend
  npm test
  ```
- **SQL Stored Procedures & Triggers:** [schema-mysql-procedures-triggers.sql](./database/schema-mysql-procedures-triggers.sql)
- **Bug Report & Troubleshooting:** [BUG_REPORT_AND_TROUBLESHOOTING.md](./docs/BUG_REPORT_AND_TROUBLESHOOTING.md)
