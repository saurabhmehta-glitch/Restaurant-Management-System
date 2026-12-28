# Restaurant Table Reservation & Menu Management System

A full-stack restaurant operations application for managing table reservations, customers, dining tables, menu categories and menu items. The system combines an Angular dashboard with a Spring Boot REST API and a MySQL database.

> **Project scope:** Designed for staff operating a single restaurant location. Online ordering, payments, delivery, POS billing, authentication and multi-restaurant support are outside the current scope.

## Features

- **Dashboard & analytics** — today's reservations, table occupancy, key totals and reservation charts.
- **Reservations** — create, view, edit, cancel and manage bookings; check table availability before confirming.
- **Booking safeguards** — server-side checks for overlapping reservations, table capacity, table status and invalid time ranges.
- **Customer management** — register, search, view and update customer records.
- **Dining table management** — manage table capacity, sections and availability status.
- **Menu management** — organize menu categories and items, update prices and availability, and maintain dietary labels.
- **REST API** — structured endpoints with validation and consistent error responses.
- **Database scripts** — schema and sample data to get a local instance running.
- **Postman collection** — API requests and automated assertions for core workflows.

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | Angular 20, TypeScript, Angular Router, HttpClient, Bootstrap 5, Bootstrap Icons, Chart.js |
| Backend | Java 21, Spring Boot 3.4, Spring Web, Spring Data JPA, Hibernate, Bean Validation, Maven Wrapper |
| Database | MySQL 8.x, InnoDB |
| API testing | Postman (Newman-compatible collection) |

## Architecture

```text
Angular frontend (localhost:4200)
          │ HTTP / JSON
          ▼
Spring Boot REST API (localhost:8080)
  Controller → Service → Repository → Entity
          │ JDBC / JPA
          ▼
MySQL database (restaurant_db)
```

The backend uses a layered structure. Controllers handle HTTP requests, services enforce business rules, repositories provide persistence, and JPA entities map the relational model. The Angular application communicates with the backend through services using `HttpClient`.

## Repository layout

```text
restaurant-management-system/
├── backend/
│   └── restaurant-springboot/   # Spring Boot REST API
├── frontend/
│   └── restaurant-angular/      # Angular application
├── database/
│   ├── schema.sql               # Database and table definitions
│   └── sample-data.sql          # Demo records
├── docs/
│   ├── ER-diagram.md
│   ├── ER-diagram.png
│   └── ER-diagram.svg
├── postman/
│   └── restaurant-api.json      # API collection
├── .gitignore
├── CONTRIBUTING.md
├── SECURITY.md
└── README.md
```

## Prerequisites

Install the following before running the application:

- **Java JDK 21**
- **Node.js** compatible with Angular 20 (20.19+, 22.12+ or 24.x)
- **MySQL Server 8.x**
- npm (included with Node.js)

Maven does not need to be installed separately; the backend includes the Maven Wrapper. Check your installations:

```bash
java -version
node --version
npm --version
mysql --version
```

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/restaurant-management-system.git
cd restaurant-management-system
```

Replace `<your-username>` with your GitHub username after creating the repository.

### 2. Create the database

Start your MySQL server, then run the schema and sample-data scripts from the repository root:

```bash
mysql -u root -p < database/schema.sql
mysql -u root -p restaurant_db < database/sample-data.sql
```

The schema script creates the `restaurant_db` database and its tables. **It drops and recreates the project's tables**, so do not run it against a database containing data you need to keep.

### 3. Configure and start the backend

The backend reads its database connection from environment variables. The example file is at `backend/restaurant-springboot/.env.example`; it is a reference only and is not automatically loaded by Spring Boot.

From the repository root, set your own credentials in the terminal session.

**macOS / Linux**

```bash
export DB_URL='jdbc:mysql://localhost:3306/restaurant_db?useSSL=false&allowPublicKeyRetrieval=true'
export DB_USERNAME='root'
export DB_PASSWORD='your_mysql_password'
export SERVER_PORT=8080
export CORS_ALLOWED_ORIGINS='http://localhost:4200'
cd backend/restaurant-springboot
./mvnw spring-boot:run
```

**Windows PowerShell**

```powershell
$env:DB_URL='jdbc:mysql://localhost:3306/restaurant_db?useSSL=false&allowPublicKeyRetrieval=true'
$env:DB_USERNAME='root'
$env:DB_PASSWORD='your_mysql_password'
$env:SERVER_PORT='8080'
$env:CORS_ALLOWED_ORIGINS='http://localhost:4200'
cd backend/restaurant-springboot
.\mvnw.cmd spring-boot:run
```

Keep the backend terminal running. The API is available at `http://localhost:8080/api`.

### 4. Install and start the frontend

Open a second terminal from the repository root:

```bash
cd frontend/restaurant-angular
npm install
npm start
```

Open `http://localhost:4200` in your browser. The frontend's API base URL is configured in `src/environments/environment.ts`.

### 5. Verify the application

- Frontend: `http://localhost:4200`
- API smoke test: `http://localhost:8080/api/dining-tables`

Make sure MySQL and the backend are running before using the frontend.

## API overview

Base URL: `http://localhost:8080/api`

| Resource | Common operations |
|---|---|
| `/menu-categories` | List, retrieve, create, update and delete categories |
| `/menu-items` | List, retrieve, create, update and delete menu items |
| `/dining-tables` | List, retrieve, create, update and delete tables |
| `/customers` | List/search, retrieve, create, update and delete customers |
| `/reservations` | List/search, retrieve, create, update, cancel and delete reservations |
| `/reservations/availability` | Check table availability for a date and time range |
| `/analytics/summary` | Retrieve reservation analytics for a date range |

For endpoint parameters, request examples and response bodies, import `postman/restaurant-api.json` into Postman.

## Database design

The database contains five main tables: `menu_categories`, `menu_items`, `dining_tables`, `customers` and `reservations`.

- A menu category can contain multiple menu items.
- A customer can have multiple reservations.
- A dining table can be associated with multiple reservations over time.

See the [ER diagram](docs/ER-diagram.md) and SQL files in `database/` for the detailed schema, keys and constraints.

## Testing

### Backend

From `backend/restaurant-springboot`:

```bash
./mvnw test
```

On Windows PowerShell, use `.\mvnw.cmd test`.

### Frontend

From `frontend/restaurant-angular`:

```bash
npm test
npm run build
```

### API collection

1. Start MySQL and the Spring Boot backend.
2. Import `postman/restaurant-api.json` into Postman.
3. Run the collection using its default request order.

The collection includes CRUD, validation, reservation conflict, capacity, cancellation and analytics scenarios. You can also run it with Newman:

```bash
npx newman run postman/restaurant-api.json
```

## Security notes

- Never commit real database passwords, API keys, tokens or local environment files.
- Use your own database credentials; do not use production credentials for local development.
- The current project is intended as a local/demo application. Authentication and authorization are not included in its stated scope.
- Review `SECURITY.md` before reporting a vulnerability.

## Known scope and limitations

This version is a staff-facing, single-location management system. It does not currently implement user login/roles, payment processing, online ordering, delivery, POS billing or multi-tenant restaurant support. Do not expose the demo API publicly without adding appropriate authentication, authorization and deployment hardening.

## Documentation

- [Entity relationship diagram](docs/ER-diagram.md)
- [Database schema](database/schema.sql)
- [Sample data](database/sample-data.sql)
- [Postman API collection](postman/restaurant-api.json)
- [Contribution guidelines](CONTRIBUTING.md)
- [Security policy](SECURITY.md)

## License

No license has been assigned to this repository yet. Unless a license is added, the default copyright rules apply and others do not automatically have permission to reuse, modify or distribute the code.
