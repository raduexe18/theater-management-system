# Theatre Management System

A full-stack web application for managing theatres, shows, performances and ticket reservations. It is built with **Java 17, Spring Boot 3, Spring Data JPA, Thymeleaf and Microsoft SQL Server**.

The project covers the whole stack: the relational schema, the Spring Boot backend, and a server-rendered Thymeleaf UI.

## Tech stack

| Layer | Technology |
|-------|------------|
| Language | Java 17 |
| Framework | Spring Boot 3.5 (Spring Web, Spring Data JPA) |
| Templates | Thymeleaf (server-rendered UI) |
| Database | Microsoft SQL Server (`mssql-jdbc` driver) |
| Build | Maven (Maven Wrapper included) |

## Architecture

The app follows a layered MVC structure. Data access is hybrid:

- **Spring Data JPA** handles standard CRUD operations.
- **Native SQL** handles multi-table joins and reporting queries.

<!-- TODO: add 2-3 lines naming the real packages (controller / service / repository / model) after checking src/main/java -->

## Database schema

The database `TeatruProiectDB` has 7 tables. Table and column names are in Romanian, as in the original course project.

| Table | Meaning |
|-------|---------|
| `TEATRU` | Theatre (name, address, phone) |
| `SALA` | Hall inside a theatre (name, capacity) |
| `SPECTACOL` | Show (title, duration, director) |
| `REPREZENTATIE` | A scheduled performance of a show in a hall (date/time, ticket price) |
| `CLIENT` | Customer (CNP is unique, name, email, phone) |
| `REZERVARE` | Reservation made by a client for a performance (number of tickets, status) |
| `BILET` | Ticket belonging to a reservation (row and seat) |

Reservation status values in the sample data are `Confirmata`, `In asteptare` and `Anulata` (confirmed, pending, cancelled).

```mermaid
erDiagram
    TEATRU ||--o{ SALA : has
    SALA ||--o{ REPREZENTATIE : hosts
    SPECTACOL ||--o{ REPREZENTATIE : "is performed as"
    CLIENT ||--o{ REZERVARE : makes
    REPREZENTATIE ||--o{ REZERVARE : "is reserved in"
    REZERVARE ||--o{ BILET : contains
```

## Getting started

### Prerequisites

- JDK 17 or newer
- Microsoft SQL Server (any recent version) and SQL Server Management Studio, or another tool that can run a `.sql` script

### 1. Create the database

1. Open `backup.sql` in SQL Server Management Studio.
2. The script creates the database file paths for a default Windows installation (`C:\Program Files\Microsoft SQL Server\...`). If your installation path is different, edit the two `FILENAME` lines near the top of the script.
3. Run the script. It creates the database, the 7 tables, the constraints, and some **fictional** sample data.

### 2. Configure the connection

Set your SQL Server address, database name, username and password in the application configuration under `src/main/resources/`.

<!-- TODO: confirm the exact file name (application.properties / application.yml) and show the 4-5 property lines with placeholder values. Make sure NO real password is committed to the repo. -->

### 3. Run the application

```bash
# Linux / macOS
./mvnw spring-boot:run

# Windows
mvnw.cmd spring-boot:run
```

Then open `http://localhost:8080` (the default Spring Boot port, unless you changed it in the configuration).

## Screenshots

<!-- TODO: add 2-3 screenshots (show list, reservation form, report page) in a /docs folder and link them here. This is the single biggest improvement for a recruiter skimming the repo. -->

## Project status

University project. All data in `backup.sql` is sample data for demonstration only.
